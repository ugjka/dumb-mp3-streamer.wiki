# Install sox
Check your distro for package sox

## Next step should work on most linux systems out of box

```sox -t alsa default -t mp3 - | dumb-mp3-streamer -live true```

## That's it!