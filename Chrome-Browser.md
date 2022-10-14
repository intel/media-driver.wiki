- Install media driver following [Build media driver from source code](https://github.com/intel/media-driver/wiki/Build-media-driver-from-source-code)
- Install Chrome browser if you don't have. <BR/>
Hardware accelerated video decoding is available on Intel via VA-API in the latest Chrome browser, but seems it's not enabled by default. We should enable it by running following command:
```
$ google-chrome --disable-gpu-driver-bug-workarounds --ignore-gpu-blocklist --enable-gpu-rasterization --enable-zero-copy --enable-features=VaapiVideoDecoder --disable-features=UseChromeOSDirectVideoDecoder
```
For test purpose, install h264ify extension which makes YouTube stream H.264 videos instead of VP8/VP9 videos.

- Then play video in YouTube to check if hardware decoding worked. <BR/>
- Install intel-gpu-tools which can help to check if hardware decoding is enabled.
```
$ sudo apt install intel-gpu-tools
$ intel_gpu_top
```
Following is an example, if have workloads in Video engine, then hardware decoding works.
![image](https://user-images.githubusercontent.com/48201750/195755272-c45d6b26-7a99-419c-9252-22363d8b86ee.png)
