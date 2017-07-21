## Grabbing latest prebuilt binaries

[CI Builds](https://3dtoolkitstorage.blob.core.windows.net/builds/index.html) - Not recommended

[Pull Request CI Builds](https://3dtoolkitstorage.blob.core.windows.net/pullrequests/index.html) - Not recommended

[Release/Stable Tagged Builds](https://3dtoolkitstorage.blob.core.windows.net/releases/index.html)

## Installing Prebuilt Libraries for /3dtoolkit-directx

After cloning this repository, run  .\setup.cmd  before opening the Project/Solution structure.

This will install and configure the following:

    •32bit and 64bit Debug, Release, Exes, Dlls and PDBs from this commit [Chromium m58 release](https://chromium.googlesource.com/chromium/src/+/2b7c19d3)

    •[This patch](https://github.com/CatalystCode/3dtoolkit/blob/master/.%5CWebRTCLibs%5Cnvencoder.patch) will be applied to the above

    •32bit and 64bit Debug and Release libraries for DirectX Toolkit

    •[WebRTC-UWP M54](https://github.com/webrtc-uwp/webrtc-uwp-sdk) synced release for UWP-based clients (Hololens)


>Note: We can't currently use the [directxtk nuget](https://www.nuget.org/packages?q=directxtk) because they don't provide static linking targets for release builds.


Once you see  Libraries retrieved and up to date  you may proceed and open the 3DStreamingToolkit.sln solution.


## Build output

Build the solution from Visual Studio, and look in:

    • \3dtoolkit-directx\Samples\**\Build\**  for server binaries.

    • \WebRTCNativeClient\Build\**  for the native client binaries.

    • \WebRTCLibs\**\Exe\**  for the sample signaling, turn and stun server binaries.


## Building HoloLens Unity client


>Note: Make sure you have Unity version 5.6.1f1 with UWP tools support.

You can find the HoloLens Unity client sample in  \Samples\Client\Unity . The HoloLens client is using a native dll library for video decoding that needs to be built before you open the sample in Unity. Follow these steps:

    •Open  3DStreamingToolKit.sln  from the root folder

    •Switch the build configuration to Release mode and x86.

    •Under  Plugins -> UnityClient , find TexturesUWP project and open TexturesUWP.cpp.

    •Build TexturesUWP and WebRtcWrapper. This will copy the necessary dll's to the Unity project folder.

    •Open Unity and open the HoloLens client folder  \Samples\Client\Unity  and open StereoSideBySideTexture scene.

    •Open ControlScript.cs under the Scripts folder. (For now) You need to manually set the texture resolution depending on what server you are using.

    •Modify the constant attributes textureWidth and textureHeight. These are the resolutions for our current server implementations: 

        ◦MultithreadedServer - 1280 x 720

        ◦MultithreadedServerStereo - 2560 x 720

        ◦SpinningCubeServer - 640 x 480

        ◦SpinningCubeServerStereo - 1280 x 480

    •In the Awake() function, uncomment //Azure Host Details to use the Azure signalling server or use the local host address to test on your machine.

    •Go to  File -> Build Settings  and select Windows Store platform. If that is not available, you need to add UWP support to your Unity installation.

    •Select SDK: Universal 10; Target Device: HoloLens; UWP Build type: D3D and UWP SDK: Latest Installed.

    •Build the project to an empty folder and open the generated UnityX86.sln.

    •Switch configuration to Release mode and x86.

    •Deploy to your machine or HoloLens. Make sure the server is running, the app will automatically connect to the ip address that was set in the step above.

    •Open the desired server and connect to the Unity client.

