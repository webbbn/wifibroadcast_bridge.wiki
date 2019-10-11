### Convert raw h.264 video over UDP to FEC encoded RTP
`gst-launch-1.0 udpsrc port=5700 caps="application/x-rtp, payload=96, clock-rate=90000" ! rtpstorage size-time=220000000 ! rtpssrcdemux ! application/x-rtp, payload=96, clock-rate=90000, media=video, encoding-name=H264 ! rtpjitterbuffer do-lost=1 latency=200 ! rtpulpfecdec pt=122 ! rtph264depay ! h264parse ! rtph264pay name=pay0 pt=96`

### Stream raw h.264 video from UDP to TCP
`gst-launch-1.0 -v udpsrc port=5600 ! h264parse ! queue ! matroskamux ! queue leaky=2 ! tcpserversink port=7001 host=0.0.0.0 recover-policy=keyframe sync-method=latest-keyframe`
