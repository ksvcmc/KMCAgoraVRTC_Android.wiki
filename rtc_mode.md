### 连麦显示模式
demo中定义了两个不同的连麦窗口显示模式:
```java
    public static final int RTC_DEFAULT_MODE = 0;
    public static final int RTC_PK_MODE = 1;
```
其中RTC_DEFAULT_MODE为画中画(大小窗口)模式，RTC_PK_MODE为PK模式。

在调用startRTC接口时，可以这样写，根据mRTCMode的值在不同模式间切换:
```java
    private void startRTC() {
        if (!isNetworkConnectionAvailable(this)) {
            makeToast("网络错误，请检查网络设置");
            return;
        }
        if (mRTCMode == DemoActivity.RTC_DEFAULT_MODE) {
            //设置连麦时小窗口位置尺寸
            mStreamer.setRTCSubScreenRect(0.6f, 0.05f, 0.35f, 0.35f, KMCAgoraStreamer
                    .SCALING_MODE_CENTER_CROP);
            //设置连麦时本地camera窗口位置尺寸
            mStreamer.setRTCMainScreenRect(0.f, 0.f, 1.0f, 1.0f,
                    KMCAgoraStreamer.SCALING_MODE_CENTER_CROP);
            //设置主窗口为camera窗口
            mStreamer.setRTCMainScreen(KMCAgoraStreamer.RTC_MAIN_SCREEN_CAMERA);
        } else if (mRTCMode == DemoActivity.RTC_PK_MODE) {
            //设置连麦时小窗口位置尺寸
            mStreamer.setRTCSubScreenRect(0.5f, 0.25f, 0.5f, 0.5f, KMCAgoraStreamer
                    .SCALING_MODE_CENTER_CROP);
            //设置连麦时本地camera窗口位置尺寸
            mStreamer.setRTCMainScreenRect(0.f, 0.25f, 0.5f, 0.5f,
                    KMCAgoraStreamer.SCALING_MODE_CENTER_CROP);
            //设置主窗口为camera窗口
            mStreamer.setRTCMainScreen(KMCAgoraStreamer.RTC_MAIN_SCREEN_CAMERA);

            mShowBgPicture = true;
            showBgPicture();
        }

        String tempChannel = "ksy24";
        mStreamer.startRTC(tempChannel);
        mIsCaling = true;

        mRTCText.setText("停止RTC");
        mRTCText.postInvalidate();
    }
```