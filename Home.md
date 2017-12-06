# 魔方连麦SDK主页

## 1. 集成说明
引入目标库, 将libs目录下的库文件引入到目标工程中并添加依赖。

可参考下述配置方式（以Android Studio为例）：
 +  推荐直接使用gradle方式集成：
  
    ```
       allprojects {
         repositories {
             jcenter()
       }
       
       dependencies {
        compile 'com.ksyun.mc:KMCAgoraVRTC:1.0.1'
       }
    ```

 +  手动下载集成
   将libs目录copy到目标工程的根目录下；
   修改目标工程的build.gradle文件，配置jniLibs路径：
   
    ```
    sourceSets {
        main {
            jniLibs.srcDirs = ['libs']
        }
    }
    ```

## 2. 运行环境  
    支持的CPU架构：armv7, arm64, x86