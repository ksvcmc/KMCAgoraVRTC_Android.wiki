# 连麦音视频数据回调

## 注册回调
   连麦的音视频数据，可通过KMCAgoraVRTC的setDataCallback方法进行注册
   ```java
public void setDataCallback(KMCAgoraVRTCCallback callback)
   ```

## KMCAgoraVRTCCallback接口说明

### v2.x接口
   * 远端视频数据回调

```java
/**
  * @buffer 视频数据
  * @format 视频参数
  * @pts 时间戳
  */
void onReceiveRemoteVideoFrame(int uid, ByteBuffer buffer, VideoFormat format, long pts)
```
   
   * 本地音频数据回调

```java
/**
  * @buffer 音频数据
  * @format 音频参数
  * @pts 时间戳
  */
void onReceiveLocalAudioFrame(int uid, ByteBuffer buffer, AudioFormat format, long pts)
```


   * 远端音频数据回调

```java
/**
  * @buffer 音频数据
  * @format 音频参数
  * @pts 时间戳
  */
void onReceiveRemoteAudioFrame(ByteBuffer buffer, AudioFormat format, long pts)
```

## v1.x接口
   * 远端视频数据回调

```java
/**
  * @buffer 视频数据
  * @format 视频参数
  * @pts 时间戳
  */
void onReceiveRemoteVideoFrame(ByteBuffer buffer, VideoFormat format, long pts)
```

   * 本地音频数据回调

```java
/**
  * @buffer 音频数据
  * @format 音频参数
  * @pts 时间戳
  */
void onReceiveLocalAudioFrame(ByteBuffer buffer, AudioFormat format, long pts)
```


   * 远端音频数据回调

```java
/**
  * @buffer 音频数据
  * @format 音频参数
  * @pts 时间戳
  */
void onReceiveRemoteAudioFrame(int uid, ByteBuffer buffer, AudioFormat format, long pts) 
