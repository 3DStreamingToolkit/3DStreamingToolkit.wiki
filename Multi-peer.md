A common desired scenario is to connect multiple peers to a single instance of a server. [#152](https://github.com/CatalystCode/3dtoolkit/pull/152) added support for just this! 🎉 

## Configuring multi-peer

> For configurable multi-peer to work properly, the signaling server implementation must support [webrtc-signal-http-capacity](https://github.com/bengreenier/webrtc-signal-http-capacity).

By default, Multi-peer is enabled in our samples with support for an unlimited number of clients. However, this is likely not desired for a production scenario. To limit the number of peers that can connect to a server we must modify our code.

Today, our samples initialize the conductor (that is, the component responsible for orchestrating peer connections) with the following code:

```
// Initializes the conductor. For OpenGL, we'd use OpenGLMultiPeerConductor
DirectXMultiPeerConductor conductor(webrtcConfig, g_deviceResources->GetD3DDevice());
```

However, to enable a peer limit, this must be changed to specify such a limit. For example, to limit to `2` peers, we would do the following:

```
// Initializes with a limit. For OpenGL, we'd use OpenGLMultiPeerConductor
DirectXMultiPeerConductor conductor(webrtcConfig, g_deviceResources->GetD3DDevice(), 2);
```

## Caveats

Here are some of the caveats to keep in mind when leveraging multi-peer features:

* Nvidia [enforces](https://stackoverflow.com/questions/30490505/nvenc-fail-to-compress-h264-with-for-multiple-video-streams) a maximum of 2 gpu encoding sessions on desktop series graphics cards
* Capacity management is controlled via [signaling](https://github.com/bengreenier/webrtc-signal-http-capacity)