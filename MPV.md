- Install media driver following [Build media driver from source code](https://github.com/intel/media-driver/wiki/Build-media-driver-from-source-code)
- Install MPV

Before installing MPV media player from standard repository, update the apt repository using the command:
```
sudo apt update
```
Install MPV from the standard repository using the command below:
```
sudo apt install mpv
```

- Play video by MPV with vaapi
```
mpv -vo=gpu -hwdec=vaapi input.mp4
```