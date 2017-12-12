The WebClient sample is a vanilla JavaScript sample that supports mono rendering with input handlers for moving/rotating a 3D camera.

## Installing dependencies

The WebClient sample consumes a universal JavaScript plugin that is downloaded using the setup command. It is crucial that you [Install Dependencies](https://github.com/CatalystCode/3dtoolkit#installing-dependencies) before proceeding. 

## 3DToolkit JavaScript Library

Once the dependencies are installed, you will find `js-3dtoolkit.js` and `js-3dtoolkit.min.js` inside the web client sample folder. The min version is used by default, however, you can switch to the debug version in order to see the source code behind the library. 

This library is responsible for connecting to the signaling server, exposing the data channel, connecting/disconnection to peers and handling the SDP offer between peers. By default, the library will request H264 video encoding when connecting to a peer. This is required for the low latency scenarios enabled by this toolkit. 

## Config file

In order to connect to a specific signaling and turn server, you need to modify the values inside `app.js`:
```  
var pcConfigStatic = {
    'iceServers': [{
        'urls': 'turn server goes here',
        'username': 'username goes here',
        'credential': 'password goes here',
        'credentialType': 'password'
    }],
    'iceTransportPolicy': 'relay'
  };
```
For more information read the [sample implementation configuration files](https://github.com/CatalystCode/3dtoolkit/wiki/JSON-Config-Files).

## How it works

Once the config settings are changed, the client will require a server to connect to. In this toolkit, we have a few [Sample Servers](https://github.com/CatalystCode/3dtoolkit/tree/master/Samples/Server). 

When both the client and server are connected to the same signaling server, they will appear in the peer list. 
![capture2](https://user-images.githubusercontent.com/10086264/33888334-64db4d18-df55-11e7-830a-174b9049cceb.PNG)

You can initiate the connection using the client or server, simply select the peer from the list and press join. That will start the video streaming and you can use Click+Drag to rotate the camera or CTRL+Drag to move the camera. 
![webclient](https://user-images.githubusercontent.com/10086264/33888182-fcf9e236-df54-11e7-9eac-0ba8f50cf0a4.PNG)


