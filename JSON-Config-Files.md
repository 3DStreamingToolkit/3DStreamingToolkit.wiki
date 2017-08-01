# WebRTC Configuration (webrtcConfig.json)

3DToolkit's sample server and client applications make use of an external JSON configuration file (webrtcConfig.json) to manage the connections to the Signaling and TURN services.  Below is an example webrtcConfig.json file.  This file contains placeholders for server addresses and login credentials from your server setup.  This file should be placed in your executable directory.

    {
      "iceConfiguration": "relay",
      "turnServer": {
        "uri": "turn:<url>:5349",
        "username": "<username>",
        "password": "<password>"
      },
      "server": "<url>",
      "port": 80
      "heartbeat": 5000
    }


# NVEncode Configuration (nvEncConfig.json)

3DToolkit's sample server applications make use of an external JSON configuration file (nvEncConfig.json) to manage the settings used for video encoding.  Below is an example nvEncConfig.json file. This file should be placed in your executable directory.

    {
      "useSoftwareEncoding": false,
      "serverFrameCaptureFPS": 60,
      "NvencodeSettings": {
        "bitrate": 5500000,
        "minBitrate": 0,
        "fps": 60,
        "qp": 5,
        "intraRefreshPeriod": 60,
        "intraRefreshEnableFlag": true,
        "intraRefreshDuration": 6,
        "enableTemporalAQ": false,
        "invalidateRefFramesEnableFlag": true,
        "nvEncodeProfile": 2,
        "nvEncodeProfile_comment": "nvEncodeProfile enums: 1 - NV_ENC_H264_PROFILE_MAIN_GUID; 2 - N V_ENC_PRESET_LOW_LATENCY_HQ_GUID; 3 - NV_ENC_H264_PROFILE_STEREO_GUID; 0 - NV_ENC_CODEC_PROFILE_AUTOSELECT_GUID"
      }
    }
