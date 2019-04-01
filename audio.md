### uaudio settings 
```
xset b off`
doas sysctl hw.snd.default_unit=3`
doas sysctl dev.pcm.3.bitperfect=0`
doas sysctl hw.snd.feeder_eq_exact_rate=1`
doas sysctl hw.usb.uaudio.default_bits=24`
doas sysctl hw.usb.uaudio.default_rate=96000`
doas sysctl hw.snd.vpc_0db=60`
doas sysctl dev.pcm.3.play.vchanformat=s24le:2.0`
doas sysctl dev.pcm.3.play.vchans=8`
doas sysctl dev.pcm.0.play.vchanrate=96000`
doas sysctl hw.snd.maxautovchans=8`
mixer vol 85`
mixer pcm 85`
```

### mpd
```
audio_output {
     type        "oss"
     name        "USB Audio"
     device      "/dev/dsp"   
     format      "96000:24:2"
     mixer_type      "hardware"   
     mixer_device    "/dev/mixer"     
     mixer_control   "PCM"        
}
```
