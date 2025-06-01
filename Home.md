Welcome to the pedalboard-soundcard wiki!


# Configuration Raspberry OS

Add the following to your `/boot/firmware/config.txt`

```
dtoverlay=hifiberry-dacplusadcpro
```

To disable all other audio devices:

```
dtparam=audio=off
dtoverlay=vc4-kms-v3d,noaudio
```



