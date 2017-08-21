### 连麦状态回调

回调接口

```java

public interface KMCAgoraEventListener {
    //加入频道结果
    int JOIN_CHANNEL_RESULT = 1;
    //收到remote端第一帧视频数据
    int FIRST_FRAME_DECODED = 2;
    
    int ON_VENDOR_MSG = 3;
    //有用户加入
    int USER_JOINED = 4;
    //错误
    int ERROR = 5;
    //离开频道的回调
    int LEAVE_CHANNEL = 6;
    //用户退出连麦
    int USER_OFFLINE = 7;

    void onEvent(int event, Object... data);
}
```

状态回调函数需在KMCAgoraVRTC类的registerEventListener中注册，  
demo中示例在KMCAgoraStreamer类中，

```java
mRTCClient.registerEventListener(new KMCAgoraEventListener() {
            @Override
            public void onEvent(int event, Object... data) {
                switch (event) {
                    case KMCAgoraEventListener.USER_JOINED: {
                        mRTCClient.startReceiveRemoteData();
                        break;
                    }

                    case KMCAgoraEventListener.JOIN_CHANNEL_RESULT: {
                        boolean success = (Boolean) data[0];
                        mRTCClient.startReceiveRemoteData();
                        break;
                    }

                    case KMCAgoraEventListener.FIRST_FRAME_DECODED: {
                        //收到辅播数据后，设置辅播画面为大窗口
                        setAudioMode(mHeadSetPlugged ? AudioManager.MODE_IN_COMMUNICATION :
                                AudioManager.MODE_NORMAL);
                        mIsRemoteConnected = true;
                        updateRTCConnect(mRTCMainScreen);
                        Log.d(TAG, "onFirstRemoteVideoDecoded " + Arrays.toString(data));
                        break;
                    }

                    case KMCAgoraEventListener.LEAVE_CHANNEL: {
                        // temporarily only one remote stream supported, so reset uid here
                        mIsRemoteConnected = false;
                        mRTCClient.stopReceiveRemoteData();
                        updateRTCConnect(RTC_MAIN_SCREEN_CAMERA);
                        if(!mIsCalling) {
                            if ((mIsRecording || mIsFileRecording) &&
                                    !mAudioCapture.isRecordingState()) {
                                mAudioCapture.start();
                            }
                        }
                        break;
                    }

                    case KMCAgoraEventListener.USER_OFFLINE: {
                        //辅播断开后，设置主播画面为大窗口
                        mIsRemoteConnected = false;
                        updateRTCConnect(RTC_MAIN_SCREEN_CAMERA);
                        break;
                    }

                    case KMCAgoraEventListener.ERROR: {
                        int errorCode = (Integer) data[0];
                        if (errorCode == AgoraErrorCode.ERR_INVALID_APP_ID) {
                            Log.e(TAG, "invalid app id");
                        }
                    }
                }
            }
        });
```