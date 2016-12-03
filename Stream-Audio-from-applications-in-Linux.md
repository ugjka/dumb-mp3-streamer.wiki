# Tutorial
## First Create Loopback audio device
```sudo modprobe snd-aloop```

## Set Loopback device to be your default in Pulseaudio

![Pulse Device](https://img.ugjka.net/yIUgxNtS.png)

## Now start your application
In pavucontrol your application should appear using Loopback Analog Stereo

![pavucontrol](https://img.ugjka.net/vblPkisB.png)

## Now let's use sox to do the magic

```sox -t alsa hw:1,1 -t mp3 - | dumb-mp3-streamer -live true```

If you have multiple audio cards you'll need to adjustt hw1,1 part to something else like hw2,1 check `arecord -l` for your Loopback number