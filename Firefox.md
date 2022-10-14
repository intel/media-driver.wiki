- Install media driver following [Build media driver from source code](https://github.com/intel/media-driver/wiki/Build-media-driver-from-source-code)
- Install firefox if you don't have. <BR/>
Hardware accelerated video decoding is available on Intel via VA-API, it's enabled by default since firefox-101.0.1-4. <BR/>
For test purpose, install h264ify extension which makes YouTube stream H.264 videos instead of VP8/VP9 videos. <BR/>
Then play video in YouTube to check if hardware decoding worked. <BR/>
- Install intel-gpu-tools which can help to check if hardware decoding is enabled.
```
$ sudo apt install intel-gpu-tools
$ intel_gpu_top
```
Following is an example, if have workloads in Video engine, then hardware decoding works.
![image](https://user-images.githubusercontent.com/48201750/195738292-10421917-a7b4-406b-a999-62ec7cabab2f.png)

### Note: If hardware decoding doesn't work, you can try to set `media.hardware-video-decoding.force-enable = true` in about:config.