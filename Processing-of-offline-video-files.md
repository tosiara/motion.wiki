Sometimes motion is useful to process a pre-recorded video file form a camera or a third-party recording system.

You can process a file with 25fps original frame rate at a higher rate, depending on your resources. For example, 250 fps.

The most efficient config so far found is:

```
netcam_url file:///tmp/CAM09_20220121090602_584364.avi
netcam_params capture_rate=250

netcam_high_url file:///tmp/CAM09_20220121090602_584364.avi
netcam_high_params capture_rate=250

mask_file mask.pgm

width 1920
height 1080
framerate 250

# motion detection params are reduced by 10
event_gap 6
movie_max_time 60
locate_motion_mode on
threshold 10

timelapse_interval 0

picture_output best
movie_output on
movie_passthrough on
movie_codec mp4

picture_filename %v
movie_filename %v

stream_port 8081

```

The recorded movies will be faster and there is no way to fix it from the motion side yet. But you can change the framerate using ffmpeg later:

```
# slow down 10x times
ffmpeg -itsscale 10 -i /tmp/01-20220126-1203.mp4 -codec copy /tmp/01-20220126-1203-fpsfixed.mp4
```