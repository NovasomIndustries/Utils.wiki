Play video with gst-play
cd /tmp
wget http://192.168.10.120/Interstellar.mp4
gst-play-1.0 Interstellar.mp4


Play video with gst-launch ( better and suspendable )

cd /tmp
wget http://192.168.10.120/Interstellar.mp4
gst-play-1.0 Interstellar.mp4
gst-launch-1.0 playbin uri=file:///tmp/Interstellar.mp4
