# Tutorial
## First Create Loopback audio device
```sudo modprobe snd-aloop```

## Set Loopback device to be your default in Pulseaudio

![Pulse Device](https://img.ugjka.net/yIUgxNtS.png)

## Now start your application
In pavucontrol your application should appear using Loopback Analog Stereo

![pavucontrol](https://img.ugjka.net/vblPkisB.png)

## Now let's use arecord to pipe audio into mp3 transcoder and then into dumb-mp3-streamer

```arecord -B 2000000 -D hw:1,1 -f cd | lame - - | dumb-mp3-livestreamer```