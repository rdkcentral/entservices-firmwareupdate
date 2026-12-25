# FirmwareUpdate Plugin Specification (firmware-update)

## Purpose

Baseline specification of the as-built behavior of the FirmwareUpdate plugin (required by OpenSpec validation; the template's Overview follows).

## Overview

The FirmwareUpdate plugin (callsign `org.rdk.FirmwareUpdate`, interface `Exchange::IFirmwareUpdate` v1.0.0) is a Thunder (WPEFramework) plugin for RDK devices. It flashes a locally available firmware image, reports validation and flashing progress through state and percentage notifications, controls the AutoReboot feature flag, and coordinates with PowerManager so that deep sleep is deferred while a flash is in progress. This spec describes the behavior as built (shipped code and interface headers), not an intended future design.

## Description

The plugin has two parts. `FirmwareUpdate` is the in-process plugin that registers the JSON-RPC methods and forwards notifications. `FirmwareUpdateImplementation` runs out-of-process and implements `IFirmwareUpdate` and `IConfiguration`.

## Requirements

### Requirement: Plugin identity and configuration
The plugin SHALL be exposed with callsign `org.rdk.FirmwareUpdate` and API version 1.0.0, with precondition `Platform`. Its autostart (default `true`) and startup order (default `51`) SHALL be configurable through the `PLUGIN_FIRMWAREUPDATE_AUTOSTART` and `PLUGIN_FIRMWAREUPDATE_STARTUPORDER` build options. The implementation SHALL be loaded as a root object from `libWPEFrameworkFirmwareUpdateImplementation.so` in the mode set by `PLUGIN_FIRMWAREUPDATE_MODE`.

#### Scenario: Default build configuration
- **WHEN** the plugin is built without overriding the build options
- **THEN** the generated configuration has callsign `org.rdk.FirmwareUpdate`, autostart `true`, startup order `51`, and precondition `Platform`

### Requirement: Plugin lifecycle
On `Initialize`, the plugin SHALL instantiate `FirmwareUpdateImplementation` through `Root<IFirmwareUpdate>` with a 5000 ms timeout. It SHALL call `IConfiguration::Configure` with the shell, register its notification sink with the implementation, and register the JSON-RPC methods and events. If the implementation cannot be created, `Initialize` SHALL return the message `FirmwareUpdate plugin could not be initialised` and deinitialize. On `Deinitialize`, the plugin SHALL unregister its notification sink and the JSON-RPC methods, release the implementation, and terminate the remote connection if one exists. When the remote connection of the implementation is deactivated, the plugin SHALL submit a `DEACTIVATED` job for itself with reason `FAILURE`.

#### Scenario: Implementation fails to load
- **WHEN** `Root<IFirmwareUpdate>` returns null during `Initialize`
- **THEN** `Initialize` returns `FirmwareUpdate plugin could not be initialised` and the plugin releases the resources it acquired

#### Scenario: Out-of-process implementation dies
- **WHEN** the remote connection hosting the implementation is deactivated
- **THEN** the plugin is deactivated with reason `FAILURE`

### Requirement: JSON-RPC and COM-RPC surface
The plugin SHALL provide the methods `updateFirmware`, `getUpdateState` and `setAutoReboot`. It SHALL provide the notifications `onUpdateStateChange` and `onFlashingStateChange`. All five SHALL be available over JSON-RPC under `org.rdk.FirmwareUpdate`. The COM-RPC interface SHALL additionally expose `Register` and `Unregister` for `IFirmwareUpdate::INotification`. For JSON-RPC errors whose code is an entservices error code, the plugin SHALL replace the error message with the entservices message for that code.

#### Scenario: Methods are registered
- **WHEN** the plugin is initialized successfully
- **THEN** `updateFirmware`, `getUpdateState` and `setAutoReboot` exist on the JSON-RPC handler

#### Scenario: Entservices error code
- **WHEN** a method fails with `ERROR_FIRMWAREUPDATE_INPROGRESS`
- **THEN** the JSON-RPC error message is `Firmware update already in progress`

### Requirement: State and substate model
The plugin SHALL use these states: `VALIDATION_FAILED`(1), `FLASHING_STARTED`(2), `FLASHING_FAILED`(3), `FLASHING_SUCCEEDED`(4) and `WAITING_FOR_REBOOT`(5). It SHALL use these substates: `NOT_APPLICABLE`(0), `FIRMWARE_NOT_FOUND`(1), `FIRMWARE_INVALID`(2), `FIRMWARE_OUTDATED`(3), `FIRMWARE_UPTODATE`(4), `FIRMWARE_INCOMPATIBLE`(5), `PREWRITE_SIGNATURE_CHECK_FAILED`(6), `FLASH_WRITE_FAILED`(7), `POSTWRITE_FIRMWARE_CHECK_FAILED`(8) and `POSTWRITE_SIGNATURE_CHECK_FAILED`(9). A state change with an empty substate SHALL be reported with substate `NOT_APPLICABLE`.

#### Scenario: State without substate
- **WHEN** flashing starts
- **THEN** the reported state is `FLASHING_STARTED` and the substate is `NOT_APPLICABLE`

### Requirement: updateFirmware parameter validation
`updateFirmware(firmwareFilepath, firmwareType)` SHALL validate its inputs in this order and stop at the first failure.
1. An empty `firmwareFilepath` returns `ERROR_INVALID_PARAMETER`.
2. A `firmwareFilepath` that does not exist returns `ERROR_INVALID_PARAMETER`.
3. An empty `firmwareType` returns `ERROR_INVALID_PARAMETER`.
4. A `firmwareType` other than exactly `PCI` or `DRI` (case-sensitive) returns `ERROR_INVALID_PARAMETER`.
5. A file name without its last extension that equals the `imagename` value in `/version.txt` returns `ERROR_FIRMWAREUPDATE_UPTODATE`.
6. A call made while a flash is already in progress returns `ERROR_FIRMWAREUPDATE_INPROGRESS`.

Each failed validation SHALL record a failure status in the firmware download status file (`/opt/fwdnldstatus.txt`). Failed validation SHALL NOT start flashing, SHALL NOT emit `onUpdateStateChange`, and SHALL NOT modify the stored update state.

#### Scenario: Empty path
- **WHEN** `updateFirmware` is called with an empty `firmwareFilepath`
- **THEN** the call returns `ERROR_INVALID_PARAMETER`

#### Scenario: Wrong-case firmware type
- **WHEN** `updateFirmware` is called with an existing file and `firmwareType` `pci`
- **THEN** the call returns `ERROR_INVALID_PARAMETER`

#### Scenario: Image already installed
- **WHEN** the file name (without extension) equals the active `imagename`
- **THEN** the call returns `ERROR_FIRMWAREUPDATE_UPTODATE`, no flash starts, and no state notification is emitted

### Requirement: updateFirmware asynchronous start
When validation passes, `updateFirmware` SHALL mark flashing as in progress and start flashing on a background thread. It SHALL return `ERROR_NONE` immediately with `result.success` set to `true`. Only one flash SHALL be in progress at a time. The reboot-pending flag SHALL be cleared at the start of each accepted flash. Further progress and outcome SHALL be reported only through `onUpdateStateChange`, `onFlashingStateChange` and `getUpdateState`.

#### Scenario: Accepted request
- **WHEN** a valid file and type are submitted and no flash is running
- **THEN** the call returns `ERROR_NONE` with `result.success` true before flashing finishes

#### Scenario: Concurrent request
- **WHEN** a second `updateFirmware` is submitted while a flash is running
- **THEN** it returns `ERROR_FIRMWAREUPDATE_INPROGRESS` and the running flash is unaffected

### Requirement: Flash execution
The background flash SHALL always use the `usb` protocol with initiator `user` and maintenance flag `false`. These values are fixed in the code. It SHALL first copy the firmware file into `/tmp/USBCopy`, opening the source without following symlinks and only if it is a regular file. If the copy fails, it SHALL emit `VALIDATION_FAILED` with substate `FIRMWARE_NOT_FOUND`, clear the in-progress flag, record a failure status, release any deferred deep-sleep transaction, and stop. The flash SHALL treat `DRI` as a PDRI upgrade and `PCI` as a PCI upgrade. It SHALL read the reboot flag from the RFC parameter `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.AutoReboot.Enable`, defaulting to `false` if the read fails. If `/lib/rdk/imageFlasher.sh` exists, the flash SHALL emit `FLASHING_STARTED`, then run the script with the protocol, difw path, file name, reboot flag (`1`/`0`) and type (`pci`/`pdri`) as arguments, and treat exit code 0 as success. If the script is absent, the flash SHALL clear the in-progress flag and be handled as a failure.

#### Scenario: Copy to USB staging area fails
- **WHEN** the firmware file cannot be copied into `/tmp/USBCopy`
- **THEN** `onUpdateStateChange(VALIDATION_FAILED, FIRMWARE_NOT_FOUND)` is emitted, the stored state is updated, and flashing does not start

#### Scenario: Flasher script missing
- **WHEN** `/lib/rdk/imageFlasher.sh` does not exist
- **THEN** no `FLASHING_STARTED` is emitted and the flash ends as a failure with state `FLASHING_FAILED`

### Requirement: Flash outcome reporting
On flasher failure, the plugin SHALL emit `onUpdateStateChange(FLASHING_FAILED, NOT_APPLICABLE)`, record a failure status, and release any deferred deep-sleep transaction. On flasher success on a `mediaclient` device (per `DEVICE_TYPE` in `/etc/device.properties`), the plugin SHALL emit `onFlashingStateChange(100)`, delete the staged firmware file, write the file name to `/opt/cdl_flashed_file_name`, and emit `FLASHING_SUCCEEDED` followed by `WAITING_FOR_REBOOT`, each with substate `NOT_APPLICABLE`. On flasher success on a non-mediaclient device, the plugin SHALL record the status `Download complete`, release any deferred deep-sleep transaction, and emit no further state notification. In all cases the plugin SHALL clear the in-progress flag when the flasher exits.

#### Scenario: Flasher exits non-zero
- **WHEN** the flasher returns a non-zero exit code
- **THEN** `FLASHING_FAILED` is emitted and the stored state becomes `FLASHING_FAILED`

#### Scenario: Flasher succeeds on a mediaclient device
- **WHEN** the flasher returns 0 on a `mediaclient` device
- **THEN** `onFlashingStateChange(100)`, `FLASHING_SUCCEEDED` and `WAITING_FOR_REBOOT` are emitted in that order

### Requirement: Flashing progress notifications
While the flasher script is running, the plugin SHALL emit `onFlashingStateChange` with `percentageComplete` values 20, 40, 60, 80 and 99 at 5, 10, 15, 20 and 25 seconds after the start of the flash. It SHALL stop emitting as soon as the flash ends. Values SHALL be between 0 and 100.

#### Scenario: Fast flash
- **WHEN** the flasher finishes after 12 seconds
- **THEN** only the 20 and 40 progress values are emitted before the end of the flash

### Requirement: getUpdateState
`getUpdateState` SHALL return the last persisted state and substate as the flat JSON result `{"state": <string>, "substate": <string>}`. The state is persisted by every state notification in `/tmp/FirmwareUpdateStatus.txt` as the lines `state:<value>` and `substate:<value>`. The method SHALL return `ERROR_NONE` in all cases, including when the file is missing or malformed. In that case the result is `{"state":"","substate":"NOT_APPLICABLE"}`.

#### Scenario: State file present
- **WHEN** the state file contains `state:FLASHING_FAILED` and `substate:FLASH_WRITE_FAILED`
- **THEN** `getUpdateState` returns those values and `ERROR_NONE`

#### Scenario: No state file
- **WHEN** `/tmp/FirmwareUpdateStatus.txt` does not exist
- **THEN** `getUpdateState` returns `ERROR_NONE` with `{"state":"","substate":"NOT_APPLICABLE"}`

### Requirement: setAutoReboot
`setAutoReboot(enable)` SHALL set the RFC parameter `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.AutoReboot.Enable` to `true` or `false` (client `thunderapi`). On success it SHALL return `ERROR_NONE` with `result.success` true. If the RFC write fails, it SHALL return `ERROR_GENERAL` and SHALL NOT set `result.success` to true. The stored value SHALL be read when a flash starts, so a change affects only flashes started afterwards.

#### Scenario: Enable succeeds
- **WHEN** `setAutoReboot` is called with `enable` true and the RFC write succeeds
- **THEN** the call returns `ERROR_NONE` and `result.success` is true

#### Scenario: RFC write fails
- **WHEN** the RFC write fails
- **THEN** the call returns `ERROR_GENERAL`

### Requirement: Notification registration and delivery
`Register` SHALL add a notification sink once, ignoring duplicates, and hold a reference to it. `Unregister` SHALL remove the sink and release the reference, and SHALL return `ERROR_GENERAL` if the sink was not registered. State and progress events SHALL be dispatched on the Thunder worker pool to every registered sink and forwarded to JSON-RPC subscribers as `onUpdateStateChange(state, substate)` and `onFlashingStateChange(percentageComplete)`. If an event carries an unrecognized state string, it SHALL be dropped with an error log. An unrecognized substate SHALL be delivered as `NOT_APPLICABLE`.

#### Scenario: Duplicate registration
- **WHEN** the same sink is registered twice
- **THEN** it is stored once and receives each event once

#### Scenario: Unregister unknown sink
- **WHEN** `Unregister` is called with a sink that was never registered
- **THEN** it returns `ERROR_GENERAL`

### Requirement: PowerManager registration
On `Configure`, the implementation SHALL try to register with `org.rdk.PowerManager` as a pre-change client named `FirmwareUpdate`. If registration does not succeed, it SHALL retry every 1 second on a background thread until it succeeds or the implementation is destroyed. On destruction, it SHALL cancel the retry, stop the keep-alive, and unregister from PowerManager. Pre-change notifications SHALL be ignored while no client registration exists.

#### Scenario: PowerManager not ready at startup
- **WHEN** PowerManager is unavailable during `Configure`
- **THEN** registration is retried every second until it succeeds

### Requirement: Deep-sleep deferral
When PowerManager sends a pre-change notification for a transition into `POWER_STATE_STANDBY_DEEP_SLEEP` from `POWER_STATE_STANDBY` or `POWER_STATE_STANDBY_LIGHT_SLEEP`, the implementation SHALL behave as follows. While a flash is in progress, it SHALL delay the transition by 300 seconds and run a keep-alive that renews the delay (600 seconds) every 280 seconds for as long as the flash is in progress. While a reboot or maintenance action is pending, it SHALL delay the transition by 630 seconds and renew it every 300 seconds while that state remains. In all other cases it SHALL acknowledge the transition immediately. For any other power transition, the implementation SHALL stop any running keep-alive, forget the deferred transaction, and acknowledge immediately. The implementation SHALL never force a deep-sleep transition itself.

#### Scenario: Deep sleep requested during flash
- **WHEN** a transition from `STANDBY` to `STANDBY_DEEP_SLEEP` is announced while a flash is in progress
- **THEN** the implementation delays the transition by 300 s and keeps renewing the delay until the flash is no longer in progress

#### Scenario: Deep sleep requested while idle
- **WHEN** the same transition is announced and no flash, reboot, or maintenance action is pending
- **THEN** the implementation acknowledges the transition immediately

### Requirement: Deep-sleep release after flashing
After a flash ends, the implementation SHALL stop the keep-alive and resolve any deferred deep-sleep transaction. On flash failure, on the USB copy failure, and on success on a non-mediaclient device, it SHALL acknowledge the transaction so deep sleep can proceed. After a successful PCI flash with AutoReboot enabled, the reboot-pending state SHALL be set, which makes later deep-sleep requests follow the reboot-hold rule above. Repeated release calls without a deferred transaction SHALL have no effect.

#### Scenario: Flash fails during deferred deep sleep
- **WHEN** a flash fails after a deep-sleep transition was deferred
- **THEN** the keep-alive stops and the deferred transaction is acknowledged to PowerManager

### Requirement: No reboot performed by the plugin on the shipped flash path
On the shipped flash path (protocol `usb`), the plugin SHALL NOT reboot the device. After a successful flash on a mediaclient it SHALL emit `WAITING_FOR_REBOOT`, and the client is responsible for rebooting. The AutoReboot flag SHALL influence only the flasher script argument and the reboot-pending power hold.

#### Scenario: Flash succeeds with AutoReboot enabled
- **WHEN** a PCI flash succeeds with AutoReboot set to `true`
- **THEN** the plugin emits `WAITING_FOR_REBOOT` and does not itself invoke a reboot

### Requirement: Shutdown safety
When the implementation is destroyed, it SHALL wait for a running flash thread to finish before releasing its resources.

#### Scenario: Destroy during flash
- **WHEN** the implementation is destroyed while the flash thread is running
- **THEN** destruction waits for the thread to finish

## Architecture / Design

High-level architecture: a two-component design where an in-process plugin component bridges Thunder to an out-of-process implementation component. The implementation delegates device-specific work to a helper layer and a platform flasher script.

```
 +-------------------------------------------------------------+
 | FirmwareUpdate (in-process, IPlugin + JSON-RPC)             |
 +------------------------------+------------------------------+
                                | Root<IFirmwareUpdate>(5000 ms)
                                v
 +-------------------------------------------------------------+
 | FirmwareUpdateImplementation (out-of-process)               |
 |   IFirmwareUpdate + IConfiguration                          |
 |  - flash thread -> flashImageThread -> flashImage           |
 |                    -> /lib/rdk/imageFlasher.sh              |
 |  - progress timer -> onFlashingStateChange (20..99)         |
 |  - event Job (worker pool) -> registered INotification sinks|
 |  - PowerManager client: pre-change callback, keep-alive     |
 |                         thread, retry thread                |
 +--------------+----------------------+-----------------------+
                |                      |
                v                      v
 +-------------------------+   +-------------------------------+
 | Helper layer            |   | State and status files        |
 | FirmwareUpdateHelper.h  |   | /tmp/FirmwareUpdateStatus.txt |
 | (RFC, IARM, file, state |   | /opt/fwdnldstatus.txt         |
 |  maps, logging macros)  |   +-------------------------------+
 +-------------------------+
```

Component to code mapping:

| Component | Responsibility | Code |
|---|---|---|
| FirmwareUpdate (plugin) | Lifecycle, JSON-RPC registration, notification bridge, error assessor | `plugin/FirmwareUpdate.h`, `plugin/FirmwareUpdate.cpp` |
| FirmwareUpdateImplementation | Validation, flashing, state tracking, notifications, PowerManager coordination | `plugin/FirmwareUpdateImplementation.h`, `plugin/FirmwareUpdateImplementation.cpp` |
| Helper layer | State and substate maps, RFC and IARM wrappers, file utilities, status-file writers, logging macros | `plugin/FirmwareUpdateHelper.h`, `plugin/FirmwareUpdateImplementation.cpp` |
| Module | Thunder module name and registration | `plugin/Module.h`, `plugin/Module.cpp` |
| Configuration | Callsign, autostart, startup order, precondition, root object | `plugin/FirmwareUpdate.conf.in`, `plugin/FirmwareUpdate.config`, `plugin/CMakeLists.txt` |

- `FirmwareUpdate` aggregates `Exchange::IFirmwareUpdate` from the implementation and bridges `INotification` callbacks to JSON-RPC events.
- The implementation keeps a single instance (`instance()`), a global flash thread, an atomic in-progress flag, and a mutex that serializes flash runs.

## External Interfaces

Methods (JSON-RPC under `org.rdk.FirmwareUpdate`; COM-RPC `Exchange::IFirmwareUpdate`, `ID_FIRMWARE_UPDATE`):

| Method | Input parameters | Output / result | Error codes |
|---|---|---|---|
| `updateFirmware` | `firmwareFilepath` (string, full path), `firmwareType` (string, `PCI` or `DRI`) | `{"success": bool}` | `ERROR_INVALID_PARAMETER`, `ERROR_FIRMWAREUPDATE_UPTODATE`, `ERROR_FIRMWAREUPDATE_INPROGRESS` |
| `getUpdateState` | none | `{"state": string, "substate": string}` | none (always `ERROR_NONE`) |
| `setAutoReboot` | `enable` (bool) | `{"success": bool}` | `ERROR_GENERAL` |
| `Register` / `Unregister` (COM-RPC only) | `INotification*` | none | `ERROR_GENERAL` when unregistering an unknown sink |

Events (JSON-RPC notifications; COM-RPC `INotification`, `ID_FIRMWARE_UPDATE_NOTIFICATION`):

| Event | Parameters |
|---|---|
| `onUpdateStateChange` | `state` (string), `substate` (string) |
| `onFlashingStateChange` | `percentageComplete` (integer, 0 to 100) |

Examples (taken from `FirmwareUpdate.md`):

```json
{"jsonrpc":"2.0","id":2,"method":"org.rdk.FirmwareUpdate.updateFirmware","params":{"firmwareFilepath":"/tmp/firmware.bin","firmwareType":"PCI"}}
{"jsonrpc":"2.0","id":2,"result":{"success":true}}
{"jsonrpc":"2.0","id":0,"method":"org.rdk.FirmwareUpdate.getUpdateState"}
{"jsonrpc":"2.0","id":0,"result":{"state":"FLASHING_STARTED","substate":"FIRMWARE_OUTDATED"}}
{"jsonrpc":"2.0","id":1,"method":"org.rdk.FirmwareUpdate.setAutoReboot","params":{"enable":true}}
```

Other interface points:
- Files and scripts: `/tmp/FirmwareUpdateStatus.txt`, `/opt/fwdnldstatus.txt`, `/tmp/USBCopy`, `/opt/cdl_flashed_file_name`, `/version.txt`, `/lib/rdk/imageFlasher.sh`, `/etc/device.properties`.
- RFC parameter: `Device.DeviceInfo.X_RDKCENTRAL-COM_RFC.Feature.AutoReboot.Enable`.
- Dependencies: `org.rdk.PowerManager` (pre-change client), IARM bus.
- Interface definition: `entservices-apis/apis/FirmwareUpdate/IFirmwareUpdate.h`.

## Performance

Performance targets are the timing constants in `FirmwareUpdateImplementation.cpp`. No throughput or CPU/memory budget is defined.

| Metric | Target value |
|---|---|
| Progress events | 20, 40, 60, 80, 99 percent at 5, 10, 15, 20, 25 seconds after flash start |
| Deep-sleep hold while flashing | 300 s initial delay, renewed with 600 s every 280 s |
| Deep-sleep hold for reboot or maintenance | 630 s, renewed every 300 s |
| PowerManager registration retry | every 1 s |
| `Initialize` wait for the implementation | at most 5000 ms (latency bound) |

Test coverage: the L1 test `PowerModePreChange_DelaysDeepSleepWhileFlashing` asserts the 300 s delay, and `FlashSuccessWithRebootExtendsDeepSleepHold` asserts the 630 s delay (`Tests/L1Tests/tests/test_FirmwareUpdate.cpp`). The progress-event schedule and the 5000 ms bound are not measured by any automated test.

Results: no benchmark results are recorded.

## Security

Threat analysis (trust boundary: callers of the JSON-RPC and COM-RPC interface, and the firmware file they name):

| Threat | Mitigation in the plugin |
|---|---|
| Symlink or non-regular file supplied as firmware path | The source is opened with `O_NOFOLLOW` and rejected unless it is a regular file; the staged copy in `/tmp/USBCopy` is also created with `O_NOFOLLOW` |
| Malformed or unexpected firmware type | `firmwareType` SHALL be exactly `PCI` or `DRI`, otherwise `ERROR_INVALID_PARAMETER` |
| Nonexistent or empty path | Rejected with `ERROR_INVALID_PARAMETER` before any flash starts |
| Concurrent or repeated flash requests (denial of service, corrupted flash) | An atomic in-progress flag allows one flash at a time and returns `ERROR_FIRMWAREUPDATE_INPROGRESS` |
| Device forced into deep sleep during a flash | The plugin SHALL never force deep sleep and defers PowerManager transitions while flashing |
| Unauthorized caller | The plugin performs no caller authentication. It relies on the Thunder security token and ACL on the JSON-RPC endpoint |
| Unauthentic firmware image | The plugin performs no signature verification itself. Signature substates are declared but never emitted |

Security validation: L1 tests verify rejection of empty, missing, wrong-case, whitespace, special-character and numeric `firmwareType` values, and rejection of nonexistent paths and concurrent flashes. No dedicated security audit or scan is recorded.

## Versioning & Compatibility

- Versioning scheme: semantic versioning, major.minor.patch. The plugin reports 1.0.0 (`API_VERSION_NUMBER_MAJOR/MINOR/PATCH` = 1/0/0) and `IFirmwareUpdate` is annotated `@json 1.0.0`.
- Interface definition lives in the separate `entservices-apis` repository. The plugin and the interface version move together.
- Backward and forward compatibility: the numeric values of `State` (1 to 5) and `SubState` (0 to 9) and the JSON string names are part of the interface and SHALL NOT be changed or reused. A breaking change to a method signature requires a major version increase. New methods or events are additive and compatible.
- Migration and upgrade path: 1.0.0 is the initial interface, so no migration is required and no legacy API exists. Any future change to the interface would need a version bump and a CHANGELOG entry (`CHANGELOG.md`, `plugin/CHANGELOG.md`).

## Conformance Testing & Validation

- L1 test suite: `Tests/L1Tests/tests/test_FirmwareUpdate.cpp` (JSON-RPC registration, parameter validation, `getUpdateState` from state file, concurrent flash rejection, flash failure and success, PowerManager pre-change handling) and `Tests/L1Tests/tests/test_UtilsFile.cpp`.
- L2 test suite: `Tests/L2Tests/tests/FirmwareUpdate_L2Test.cpp` (parameter validation, up-to-date check, flash with and without `imageFlasher.sh`, flasher failure workflow).
- Automation: the tests run in CI through `.github/workflows/L1-tests.yml` and `.github/workflows/L2-tests.yml`, triggered by `.github/workflows/tests-trigger.yml`.
- How to run: `Tests/README.md` documents running the L1 and L2 tests locally with `act` against `tests-trigger.yml`. Mocks live in the `entservices-testframework` repository.
- Results: CI workflow runs report pass or fail per pull request; no coverage percentage is tracked in this repository.
- Spec structure is checked with `openspec validate firmware-update --type spec`.

## Covered Code

- plugin/FirmwareUpdate.h:
    - FirmwareUpdate
    - FirmwareUpdate::Notification::Activated
    - FirmwareUpdate::Notification::Deactivated
    - FirmwareUpdate::Notification::OnUpdateStateChange
    - FirmwareUpdate::Notification::OnFlashingStateChange
    - FirmwareUpdate::OnJSONRPCError
    - FirmwareUpdate::~FirmwareUpdate
- plugin/FirmwareUpdate.cpp:
    - FirmwareUpdate::FirmwareUpdate
    - FirmwareUpdate::~FirmwareUpdate
    - FirmwareUpdate::Initialize
    - FirmwareUpdate::Deinitialize
    - FirmwareUpdate::Information
    - FirmwareUpdate::OnJSONRPCError
    - FirmwareUpdate::Deactivated
- plugin/FirmwareUpdateImplementation.h:
    - FirmwareUpdateImplementation
    - FirmwareUpdateImplementation::PowerModeNotification
    - FirmwareUpdateImplementation::Job
    - FirmwareUpdateImplementation::Job::Create
    - FirmwareUpdateImplementation::Register
    - FirmwareUpdateImplementation::Unregister
    - FirmwareUpdateImplementation::Configure
    - FirmwareUpdateImplementation::flashImage
    - FirmwareUpdateImplementation::flashImageThread
    - FirmwareUpdateImplementation::postFlash
    - FirmwareUpdateImplementation::startProgressTimer
    - FirmwareUpdateImplementation::dispatchAndUpdateEvent
    - FirmwareUpdateImplementation::dispatchEvent
    - FirmwareUpdateImplementation::Dispatch
    - FirmwareUpdateImplementation::registerPowerManager
    - FirmwareUpdateImplementation::unregisterPowerManager
    - FirmwareUpdateImplementation::startPowerManagerRetry
    - FirmwareUpdateImplementation::stopPowerManagerRetry
    - FirmwareUpdateImplementation::completePowerModeChange
    - FirmwareUpdateImplementation::stopPowerModeKeepAlive
    - FirmwareUpdateImplementation::shutdownPowerModeKeepAlive
    - FirmwareUpdateImplementation::powerModeKeepAliveLoop
    - FirmwareUpdateImplementation::InitializeIARM
    - FirmwareUpdateImplementation::DeinitializeIARM
- plugin/FirmwareUpdateImplementation.cpp:
    - FirmwareUpdateImplementation::FirmwareUpdateImplementation
    - FirmwareUpdateImplementation::~FirmwareUpdateImplementation
    - FirmwareUpdateImplementation::instance
    - FirmwareUpdateImplementation::Configure
    - FirmwareUpdateImplementation::Register
    - FirmwareUpdateImplementation::Unregister
    - FirmwareUpdateImplementation::UpdateFirmware
    - FirmwareUpdateImplementation::GetUpdateState
    - FirmwareUpdateImplementation::SetAutoReboot
    - FirmwareUpdateImplementation::flashImageThread
    - FirmwareUpdateImplementation::flashImage
    - FirmwareUpdateImplementation::postFlash
    - FirmwareUpdateImplementation::startProgressTimer
    - FirmwareUpdateImplementation::dispatchAndUpdateEvent
    - FirmwareUpdateImplementation::dispatchEvent
    - FirmwareUpdateImplementation::Dispatch
    - FirmwareUpdateImplementation::PowerModeNotification::OnPowerModePreChange
    - FirmwareUpdateImplementation::registerPowerManager
    - FirmwareUpdateImplementation::unregisterPowerManager
    - FirmwareUpdateImplementation::startPowerManagerRetry
    - FirmwareUpdateImplementation::stopPowerManagerRetry
    - FirmwareUpdateImplementation::handlePowerModePreChange
    - FirmwareUpdateImplementation::completePowerModeChange
    - FirmwareUpdateImplementation::startPowerModeKeepAlive
    - FirmwareUpdateImplementation::stopPowerModeKeepAlive
    - FirmwareUpdateImplementation::shutdownPowerModeKeepAlive
    - FirmwareUpdateImplementation::powerModeKeepAliveLoop
    - FirmwareUpdateImplementation::InitializeIARM
    - FirmwareUpdateImplementation::DeinitializeIARM
    - FirmwareStatus
    - copyFileToDirectory
    - createDirectory
    - isMediaClientDevice
    - getDevicePropertyData
    - readProperty
    - read_RFCProperty
    - updateFWDownloadStatus
    - eventManager
    - updateUpgradeFlag
    - unsetStateRed
    - extractField
    - write_RFCProperty
    - notifyDwnlStatus
    - isMmgbleNotifyEnabled
    - updateOPTOUTFile
    - deviceSpecificRegexBin
    - deviceSpecificRegexPath
    - GetCurrentTimestamp
    - isFlashingInProgress
- plugin/FirmwareUpdateHelper.h:
    - firmwareState
    - firmwareSubState
    - FWDownloadStatus
    - eventManager
    - getDevicePropertyData
    - isMediaClientDevice
    - updateUpgradeFlag
    - extractField
    - updateFWDownloadStatus
    - read_RFCProperty
    - write_RFCProperty
    - isMmgbleNotifyEnabled
    - updateOPTOUTFile
    - notifyDwnlStatus
    - unsetStateRed
    - deviceSpecificRegexBin
    - deviceSpecificRegexPath
    - createDirectory
    - copyFileToDirectory
    - FirmwareStatus
    - GetCurrentTimestamp
    - readProperty
- plugin/FirmwareUpdate.conf.in:
    - plugin configuration (callsign, autostart, startuporder, precondition, root object)
- plugin/CMakeLists.txt:
    - PLUGIN_FIRMWAREUPDATE_AUTOSTART, PLUGIN_FIRMWAREUPDATE_STARTUPORDER
- Tests/L1Tests/tests/test_FirmwareUpdate.cpp:
    - FirmwareUpdateTest.*
- Tests/L2Tests/tests/FirmwareUpdate_L2Test.cpp:
    - FirmwareUpdateTest.*

---

## Open Queries

These behaviors are as built today. They are recorded here so later changes can address them deliberately.

- **USB success and deep sleep.** The deep-sleep acknowledgement (`completePowerModeChange`) and `postFlash` on the USB success path are compiled out. A deep-sleep transaction deferred during a successful USB flash is therefore not acknowledged by the plugin, and PowerManager's own timeout applies. Is this intended?
- **Fixed flash parameters.** Protocol `usb`, initiator `user`, and maintenance `false` are hard-coded. The non-USB flash and maintenance-manager branches exist but are not reachable through the public API. Should they remain?
- **Unused substates.** `FIRMWARE_INVALID`, `FIRMWARE_OUTDATED`, `FIRMWARE_UPTODATE`, `FIRMWARE_INCOMPATIBLE`, `PREWRITE_SIGNATURE_CHECK_FAILED`, `FLASH_WRITE_FAILED`, `POSTWRITE_FIRMWARE_CHECK_FAILED` and `POSTWRITE_SIGNATURE_CHECK_FAILED` are declared in the interface but never emitted. The up-to-date case is reported as the error code `ERROR_FIRMWAREUPDATE_UPTODATE` and not as a substate.
- **`getUpdateState` on errors.** Missing or unparsable state storage returns `ERROR_NONE` and not an error code.
- **Doc mismatch.** `FirmwareUpdate.md` shows `getUpdateState` results nested under `getUpdateStateResult` in the table. The example and the L1 tests show the flat form used above.
- **Security model.** The Security section records a threat analysis of the current code, but no authorization requirement for `updateFirmware` is defined (which callers may flash, path restrictions beyond a regular-file check, or image signature verification).
- **Performance targets.** The timings listed are implementation constants, not stated product goals, and only the 300 s and 630 s holds are asserted by tests.

## References

- `FirmwareUpdate.md` (generated API documentation)
- `ARCHITECTURE.md`, `PRODUCT.md`, `README.md`
- `entservices-apis/apis/FirmwareUpdate/IFirmwareUpdate.h` (interface definition)
- `entservices-apis/apis/entservices_errorcodes.h` (entservices error codes)

## Change History

- [2026-12-22] - openspec-explore - Created baseline spec from interface headers, plugin sources and FirmwareUpdate.md.
- [2026-12-22] - openspec-templater - Restructured to match spec template.
- [2026-12-22] - openspec-coverage - Expanded Architecture, External Interfaces, Performance, Security, Versioning and Conformance sections; completed Covered Code for header declarations and helper functions.
