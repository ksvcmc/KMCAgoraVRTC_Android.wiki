# SDK对外接口(KMCAgoraVRTC)说明
1. 鉴权   
本sdk使用简单，初次使用需要在魔方服务后台申请token，用于客户鉴权，使用下面的接口鉴权
```java
/**
  * @token 
  * @enableVideo 是否使用视频，false表示不使用视频，纯音频连麦
  * @listener 鉴权结果回调
  */
void authorize(String token, final boolean enableVideo, KMCAuthResultListener listener)
```

2. 加入一个频道

```java
/**
  * @channel 标识通话的频道名称，长度在64字节以内的字符串
  * @uid 用户ID，32位无符号整数。建议设置范围：1到(2^32-1)，并保证唯一性。
  *      如果不指定（即设为0），SDK 会自动分配一个
  */
void joinChannel(String channel, int uid)
```

3. 离开频道，即挂断或退出通话

```java
void leaveChannel()
```

4. 本地视频数据使用下面的接口发送到远端

```java
/**
  * @buf 视频数据
  * @width 宽
  * @height 高
  * @orientation 旋转角度
  * @pts 时间戳
  */
void sendVideoFrame(byte[] buf, int width, int height,
                               int orientation, long pts)
```

5. 远端视频数据回调

```java
/**
  * @buffer 视频数据
  * @format 视频参数
  * @pts 时间戳
  */
void onReceiveRemoteVideoFrame(ByteBuffer buffer, VideoFormat format, long pts)
```

6. 本地音频数据回调

```java
/**
  * @buffer 音频数据
  * @format 音频参数
  * @pts 时间戳
  */
void onReceiveLocalAudioFrame(ByteBuffer buffer, AudioFormat format, long pts)
```


7. 远端音频数据回调

```java
/**
  * @buffer 音频数据
  * @format 音频参数
  * @pts 时间戳
  */
void onReceiveRemoteAudioFrame(ByteBuffer buffer, AudioFormat format, long pts) 
```

8. 设置视频profile
```java
/**
  * @profile 视频pfile
  * @swap 是否交换宽高
  */
void setVideoProfile(int profile, boolean swap) 
```

9. 注册事件回调

```java
/**
  * @listener 事件回调
  */
void registerEventListener(KMCAgoraEventListener listener)
```

10. 获取MediaManager对象

```java
/**
  * 获取MediaManger对象
  * 通过MediaManager对象的getRtcEngine()方法可以获取当前RtcEngine
  */
MediaManager getMediaManager()
```

本sdk只封装了连麦相关的功能，可结合金山云推流sdk使用，完成音视频的合成、推流等操作。  
demo工程给出了魔方视频连麦 + 金山云推流的示例， 封装了KMCAgoraStreamer类和KMCAgoraVRTCClient类，具体可参考demo代码。