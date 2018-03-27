## Placeholder page

See https://github.com/CatalystCode/3dtoolkit/issues/99

## Building WebRTC Libraries from Source (You don't need to do this unless you are changing the encoder)

> Note: If you want to build webrtc yourself, you will need to install Visual Studio 2015 with Update 3.

[Visual Studio 2015 Update 3 Community Edition ISO](http://download.microsoft.com/download/b/e/d/bedddfc4-55f4-4748-90a8-ffe38a40e89f/vs2015.3.com_enu.iso)

[Visual Studio 2015 Update 3 Professional Edition ISO](http://download.microsoft.com/download/e/b/c/ebc2c43f-3821-4a0b-82b1-d05368af1604/vs2015.3.pro_enu.iso)

[Visual Studio 2015 Update 3 Enterprise Edition ISO](http://download.microsoft.com/download/8/4/3/843ec655-1b67-46c3-a7a4-10a1159cfa84/vs2015.3.ent_enu.iso)

Be sure to install all of the C++ language tools and the Windows Universal Components.

Once finished installing, install the [Windows DDK version 1607](https://go.microsoft.com/fwlink/p/?LinkId=526733) as it contains debugging tools needed by WebRTC.

Finally, launch PowerShell with Administrative persmissions and run 
```
.\Libraries\WebRTC\webrtcSetup.ps1 -WebRTCFolder C:\path\here
```
(If path is omitted, it will install to `C:\WebRTCSource`. **Be careful with long path names**, depot tools may fail to install.)

This will automate all of the following steps (from [here](https://webrtc.org/native-code/development/)):

1) Set environment variables
2) Download and install pre-requisites
3) Create webrtc repo from m58 Chromium release
4) Cleans repo
4) Create build definitions for Win32/64 Debug and Release
5) Run the builds for each configuration
6) Creates Dist folder structure
7) Moves all packages data to dist
8) (TODO) Auto-zip and upload to blob store

Once finished building, for local use, copy the contents of 
```
C:\<path to source>\webrtv-checkout\dist
```
to the `WebRTCLibs` folder in this repo.
