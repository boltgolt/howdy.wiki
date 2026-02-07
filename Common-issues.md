This page lists known solutions to common problems. If you have an solution to a problem that's happening a lot, please add it below.

## Issues

- [Error when installing](#error-when-installing)
- [Error while running the add or test command](#error-when-trying-to-add-a-face-model)
- [Camera IR emitters not turning on (or turning off very quickly)](#camera-ir-emitters-not-turning-on)
- [Lockscreen not unlocking](#lockscreen-not-unlocking)
- [OpenCV warning messages](#opencv-warning)
- [Nothing shows up on Fedora when `sudo`ing or logging in](#nothing-shows-up-on-fedora)

## Known solutions

### Error when installing

#### `dlib` can't be found

You might get an error message saying `try pip3 show dlib` when trying to use `howdy`. To solve this, it is best to exit any virtual environment that you might be in and run the command `pip install --break-system-packages dlib`. Only do this if you are sure about what you are doing because in some circumstances, this may break your system Python installation but in most cases it should be fine.

### Error when trying to add a face model

#### Camera not configured

You might get an error message like "Camera path is not configured correctly, please edit the 'device_path' config value".

This probably means that you (or the installer) have not configured the camera device that Howdy should use. To fix this, open a terminal and run the following to get a list of cameras that are connected to your system:

```
find /dev/v4l/by-path/*
```

Copy one of the paths returned by the command and run `sudo howdy config` to open up the Howdy config file. Go down the file until you find a line starting `device_path`. Delete the value after the `=` and paste in the camera path you copied before. It should look like this:

```
device_path = /dev/v4l/by-path/YOUR-CAMERA-PATH-HERE
```

Multiple camera paths may show up when you run the `find` command. In that case you can repeat the step before until Howdy is using the correct IR camera.

----
### Camera IR emitters not turning on

#### Setting a specific camera resolution

Some IR cameras only work at specific resolutions. Try running the following command: (replace `DEVICE_PATH` with the path found under `device_path` in `sudo howdy config`)

```
v4l2-ctl -d DEVICE_PATH --list-formats-ext
```

This command should list all available formats. For example, my cameras 340 by 340 resolution option is reported like this:

```
Size: Discrete 340x340
```

Experiment with these values by setting `frame_width` and `frame_height` in `sudo howdy config`.

You could also have the wrong video device in the config.ini. Using the linux-enable-ir-emitter, you can determine the right one.
For example:
```
$ ~/.local/bin/linux-enable-ir-emitter --grey-devices
/dev/video2
```
Then determine the device by path for that using V4l2-ctl and add that to `sudo howdy config`.
```
$ ls -l /dev/v4l/by-path/
total 0
lrwxrwxrwx 1 root root 12 Feb  4 23:34 pci-0000:00:14.0-usb-0:1:1.0-video-index0 -> ../../video0
lrwxrwxrwx 1 root root 12 Feb  4 23:34 pci-0000:00:14.0-usb-0:1:1.0-video-index1 -> ../../video1
lrwxrwxrwx 1 root root 12 Feb  4 23:34 pci-0000:00:14.0-usb-0:1:1.2-video-index0 -> ../../video2
lrwxrwxrwx 1 root root 12 Feb  4 23:34 pci-0000:00:14.0-usb-0:1:1.2-video-index1 -> ../../video3
```

#### Install linux-enable-ir-emitter
[linux-enable-ir-emitter](https://github.com/EmixamPP/linux-enable-ir-emitter) provides support for infrared cameras that are not directly supported (at the very least, the kernel must recognise your infrared camera). It can almost automatically, configure any infrared camera.

---
### Lockscreen not unlocking

#### Disabling confirmation messages

For some lockscreens, the "Identified face" message can stop a successful unlock. You can disable this message with the `no_confirmation` config option: (run `sudo howdy config` to open the config file)

```
no_confirmation = true
```

#### Lowering file security 

Your lockscreen might not be running Howdy as root, which prevents Howdy from running. Setting the execution bit so every user can run Howdy might be the solution:

```
chmod o+x /lib/security/howdy/dlib-data
```

Or, alternatively:

```
sudo chmod -R 755 /lib/security/howdy/
```

#### Howdy PAM module does not load on screensaver

---
### Opencv Warning

These warnings are not serious, to disable them add the following lines to your home `.bashrc` file:

```
sudo nano .bashrc
``` 
then add:
```
export OPENCV_LOG_LEVEL=0
export OPENCV_VIDEOIO_PRIORITY_INTEL_MFX=0
``` 

### Nothing shows up on Fedora

If you haven't configured things related to `pam.d` and `SELinux` (i.e. you just installed howdy and added a face model, but when it comes to `sudo` or logging in, nothing shows up and you still have to enter the password), then it is likely to be because your system has yet to be configured to use howdy.<br><br>
For full explanation please check out [Fedora copr](https://copr.fedorainfracloud.org/coprs/principis/howdy/).<br>
For ongoing discussion about this issue, please check out issue [#711](https://github.com/boltgolt/howdy/issues/711#issuecomment-1306559496)

Another problem could that the snapshots folder isn't created correctly and thus preventing authentication.
A solution to this problem could be to manually create the folder:

```sh
sudo mkdir /usr/lib64/security/howdy/snapshots
```


### Not working after Suspending/Hibernating with lid closed

(tested with Kubuntu 22.04)
When system wakes up from suspend or hibernation after I closed the lid (I set this as trigger for suspend-to-hibernate) Howdy isn't working anymore. Other that that its working flawlessly.

To solve just change `ignore_closed_lid = true`true` to `ignore_closed_lid = false` in `/usr/lib/security/howdy/config.ini` and reboot.
