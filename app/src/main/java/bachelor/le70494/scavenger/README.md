# Module organization

## `common/` organization

`common/` groups code by responsibility:

- `enum/`
  Small shared enumerations such as `DeviceRole` and `CameraType`.

- `model/`
  Shared persisted/runtime data models such as `DeviceConfig` and `CameraSettings`.

- `error/`
  Application-wide result and error model. `AppResult` makes success/failure explicit, and `AppError` defines typed domain-specific failure categories.

- `fragments/`
  Shared screens for setup, sender flow, and receiver flow:
  messenger selection, role selection, sender history/settings, and receiver camera/settings.

- `viewmodel/`
  Screen-level orchestration logic for the fragments in `common/fragments/`.
/
---

- `FileStoreService.kt`
  Internal storage access and JSON persistence for device config, camera settings, and temporary files.

- `MessageQueue.kt`
  Background outbound file queue that buffers and delivers files through configured messenger adapter.

- `SetupFlowHolder.kt`
  In-memory handoff state used while setup and runtime state are being assembled.

## `messengers/` organization

This package follows a port/adapter style:

- `slack/`
  Slack-specific adapter implementation and setup UI/ViewModel.

- `email/`
  Placeholder for future email-based adapter modules.

---

- `Messenger.kt`
  Outbound messaging contract used by application code.

- `MessengerConfig.kt`
  Configuration contract for messenger adapters.

- `MessengerFactory.kt`
  Adapter creation and initialization entrypoint.
