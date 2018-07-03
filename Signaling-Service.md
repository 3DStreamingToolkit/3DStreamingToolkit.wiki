# Signaling server
Every client and server application using this toolkit will need to connect to a signaling server and a TURN/STUN server. For an in-depth guide on what this means, please see Http/https [signaling server](https://www.html5rocks.com/en/tutorials/webrtc/infrastructure/) for [WebRTC](https://webrtc.org/) communication. 

As of now, we recommend [this lightweight signaling server](https://github.com/3DStreamingToolkit/signal-3dstk) if you plan to spin up your own. V1.3.0 onwards has full CORS support for running locally or in the cloud with http or https. Look at the [README and documentation](https://github.com/3DStreamingToolkit/signal-3dstk) on that page to see which extensions are available and supported.

# Configuring Your Apps To Use the Signaling Server
If you're using our client and server applications, on launch you will get a screen asking for a server and a port. Change the default values to point to the signaling server you set up above. 
> Note: If running locally this will be `http://localhost` and `3000` by default. 

For a more permanent solution, you can edit the [JSON Config File](https://github.com/CatalystCode/3dtoolkit/wiki/JSON-Config-Files#server) with your `"server": "<url>",` and `"port": 3000` 

# What About the TURN/STUN Server You Mentioned?
Right now the example applications provided are configured to expect a user-provided TURN server. However, if you edit the [JSON config files](https://github.com/CatalystCode/3dtoolkit/wiki/JSON-Config-Files) such that `"iceConfiguration": "none",` it'll default to using Google's public STUN servers. 

## Standing up production TURN/STUN/Signaling Servers

+ Signaling Server (Node.JS) -  https://github.com/bengreenier/3dtoolkit-signal
+ TURN Server (optional, needed for VPN/Proxy networks) -
  - Docker image for basic auth turn server - https://hub.docker.com/r/zolochevska/turn-server/ /https://github.com/anastasiia-zolochevska/turn-server-docker-image 
  - Docker image for certificate based turn server that uses postgresql for user storage - https://hub.docker.com/r/zolochevska/3dsrelayadmin/ / https://github.com/anastasiia-zolochevska/3dsrelay 
  - Load balanced TURN Server Set - https://github.com/anastasiia-zolochevska/azturnlb 
  - TurnAdmin Instance (container for executing turnadmin commands) - https://hub.docker.com/r/zolochevska/3dsrelayadmin/ / https://github.com/anastasiia-zolochevska/3dsrelayadmin
