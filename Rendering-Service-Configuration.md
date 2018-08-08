## Rendering Service Configuration

[[DirectX Spinning Cube Server]] and [[DirectX Multithreaded Server]] can be configured to run as rendering service (headless).

### Modify serverConfig.json

To run the app as system service, `systemService` flag must be set to `true`.

### Powershell scripts

Open powershell in *Administrator* mode, run:

* `serviceRegister.ps1` script to register the app as system service.
* `serviceDelete.ps1` script to remove the registered service.
* `serviceStart.ps1` script to start the registered service.
* `serviceStop.ps1` script to stop the running service.