# Signaling server

Http/https [signaling server](https://www.html5rocks.com/en/tutorials/webrtc/infrastructure/) for [WebRTC](https://webrtc.org/) communication

## Run locally

Simply run

    npm install
    node .\server.js

By default server will run on port 3000. Set environment variable PORT to change it.

## Deploy to Azure

[Deploy To Azure](https://deploy.azure.com/?repository=https://github.com/bengreenier/signaling-server/tree/master#/form/setup)

Azure Web Apps provides a highly scalable, self-patching web hosting service. This [quickstart](https://docs.microsoft.com/en-us/azure/app-service-web/app-service-web-get-started-nodejs) shows how to deploy a Node.js app to Azure Web Apps.

Set environment variable (application setting) WEBSITE_NODE_DEFAULT_VERSION to "8.0.0".

Specify the origins that should be allowed to make cross-origin calls in CORS section (needed for web clients). Set it to "*" to allow requests from all origins.

## Logging

If environment variable APPINSIGHTS_INSTRUMENTATIONKEY is set, logs are available in [Application insights](https://docs.microsoft.com/en-us/azure/application-insights/app-insights-nodejs).

## Authentication

Authentication with Azure Active Directory B2C is coming soon.

## Standing up production TURN/STUN/Signaling Servers

+ Signaling Server (Node.JS) - https://github.com/anastasiia-zolochevska/signaling-server
+ TURN Server (optional, needed for VPN/Proxy networks) -
  - Docker image for basic auth turn server - https://hub.docker.com/r/zolochevska/turn-server/ /https://github.com/anastasiia-zolochevska/turn-server-docker-image 
  - Docker image for certificate based turn server that uses postgresql for user storage - https://hub.docker.com/r/zolochevska/3dsrelayadmin/ / https://github.com/anastasiia-zolochevska/3dsrelay 
  - Load balanced TURN Server Set - https://github.com/anastasiia-zolochevska/azturnlb 
  - TurnAdmin Instance (container for executing turnadmin commands) - https://hub.docker.com/r/zolochevska/3dsrelayadmin/ / https://github.com/anastasiia-zolochevska/3dsrelayadmin
