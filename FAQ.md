> Note: if you don't see the answer here, **please search [our issues](https://github.com/CatalystCode/3dtoolkit/issues) for your question**, before [opening a new one](https://github.com/CatalystCode/3dtoolkit/issues/new).

The page contains some commonly asked questions, failures, and quick solutions.

### Why do server samples running on MacOS crash when trying to connect

See https://github.com/CatalystCode/3dtoolkit/issues/80 - the macbook audio driver is not supported by the version of webrtc our toolkit currently targets. The easiest workaround is to disable the audio devices.

