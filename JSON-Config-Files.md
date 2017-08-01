# WebRTC Configuration (webrtcConfig.json)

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
