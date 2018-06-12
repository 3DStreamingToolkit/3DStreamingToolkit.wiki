# Goal:

To offer an open source solution to bring 3D cloud streaming (remote rendering) capabilities to mobile and web applications. By making use of W3C and IETF standards,the solution will have and extended support matrix including all modern browsers, mobile device support including iOS, Android, and UWP as well as desktop client support on Mac, Linux, and Windows.

# Technologies:

Instead of starting to develop a solution from scratch, the team chose to evaluate existing technologies that could be leveraged to achieve the stated goals.  The team chose to make use of the WebRTC (Web Real-Time Communications) protocols and API as well as the NVEncode hardware encoding library from NVidia.

## NVEncode: ([[https://developer.nvidia.com/nvidia-video-codec-sdk]])

Most NVidia graphics cards include dedicated hardware for accelerated video encoding and this capability is engaged through NVidia's NVEncode library.  This library provides complete offloading of video encoding without impacting the rendere's graphics performance.  The 3D Streaming Toolkit project extends the native WebRTC encoder support to include NVEncode based H264 encoding.

## WebRTC: ([[http://webrtc.org/]])

The WebRTC project was released by Google in 2011 as an open source project for the development of real-time communications between browser based applications.  The stated goal of WebRTC is "To enable rich, high-quality RTC applications to be developed for the browser, mobile platforms, and IoT devices, and allow them all to communicate via a common set of protocols."  The project has been widely applied to support low latency VOIP audio and video applications.

Its protocols and APIs have been adopted and standardized by the World Wide Web Consortium (W3C) and the Internet Engineering Task Force (IETF) and broadly adopted by most browsers and platforms including Chrome, Firefox, Opera, Edge, Android, Chrome OS, Firefox OS.

Below is a diagram outlining the typical functional blocks used by WebRTC solutions.  Each client that connects to WebRTC can act as both a client and a server of audio, video, and data streams.  The clients make use of a Signaling Server to establish connectivity to one another.  Once connected, a STUN service is used to evaluate the connectivity options between clients to establish the most performant pathway for the lowest latency communications, and allows the possibility for direct peer to peer sessions.  When direct connectivity between clients is not allowed by VPN, firewall, or proxy the a TURN service is used as a message relay.

All communication between clients is managed through one or more data channels.  The Video Engine is offered as a middleware service to establish a video data channel and to automate buffer, jitter, and latency management.  The Audio Engine performs the same duties for audio connectivity and is tailored for efficient processing of voice data.  Applications are free to establish multiple data channels for custom / arbitrary formatted messages.

![Typical WebRTC usage for VOIP](http://avevawebrtc.azurewebsites.net/images/WebRTCVOIP.png)

The diagram below outlines the 3DStreamingToolkit's extensions to typical WebRTC usage.  The set of video encoders is expanded to include NVidia NVEncode hardware encoder library for real time encoding of 3D rendered content.  A custom data channel is established to manage camera transforms and user interaction events and these are applied by plugins that encapsulate rendering by Unity or native DirectX rendering engines.

![WebRTC applied to 3D Streaming](http://avevawebrtc.azurewebsites.net/images//WebRTCStreaming.png)

In practice, it is only useful to apply NVEncode on the rendering server side and the WebRTC diagram can be simplified to the diagram below.  The rendering service side can be co-located with the Signaling Server and TURN Server.  Since the TURN Service and rendering service are on the same network, there is no performance penalty for always making use of the TURN relay service and as a result the STUN service can be bypassed.

![WebRTC applied to cloud 3D Streaming](http://avevawebrtc.azurewebsites.net/images//WebRTCCloudStreaming.png)