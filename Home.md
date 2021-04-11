Issues
======
- [ ] Audio bugs (Double audio when changing ringer volume, music stops randomly somestimes when playing music...)
- [ ] DTV on D2243 devices not supported
- [ ] Notification LED works but after a notification is cleaned, LED doesn't stop flashing.
- [ ] Compass
- [X] ~~Recovery (needs a script to load recovery from FOTA partition mmcblk0p18)~~ Now we can boot it with init.sh and Magisk external support is no longer needed
- [x] ~~NFC~~ Now works ok 😁
- [X] ~~Tethering (hotspot only working with no SIM)~~ It was a kernel problem (NETFILTER was not enabled). Now it is working fine.
- [X] ~~Camera (HAL) (working partially)~~ Now it fully works using a camera wrapper library taken from Huashan.
- [X] ~~WiFi MAC (using default addresses)~~ Fixed using updateMiscTA binary and setmacaddress.sh script.
- [X] ~~Audio FX crashing on last ROM update~~ Fixed replacing some old precompiled binaries at soundfx system folder by their latest open source versions.

Current Roadmap
===============
- [ ] Fix random music stops due to buffer write error, found when dealing with apps like Spotify, SoundCloud, or loading local songs using the stock music app and the Sony Music App. It looks like it is a library problem, as when I remove almost all libs from yukon-flamingo under updateMiscTA it seems to work properly.
- [ ] Check double audio when changing ringer volume bug.
- [ ] Fix compass using Huashan implamentation with Sony DASH repo.
- [ ] Fix macaddrsetup binary using specific address for WLAN and Bluetooth on flamingo, found looking at updateMiscTA and replace this old binary.
- [ ] Fix text relocations, and if not done with music bug, remove all unnecessary libraries.
- [ ] Try to merge again the custom boot init in C++ replacing the current script we use.
- [ ] Try to fix my WiFi bug, that sometimes stops finding networks. It may be a personal problem just related with my phone, but I am not fully sure. Try to merge WCNSS driver updates on top of kernel.
- [ ] Check FM bug and try to fix it. It stops demodulating stations after the WiFi bug, which may also be related just with my phone and perhaps realted with the same problem of WiFi.
- [ ] Try to finally fix the RIL firmware install during ROM flash on recovery. Perhaps doing it like Tulip device may work. I need to work with testers.
- [ ] Check Magisk bug after updating the ROM. If Magisk was installed and ROM is updated without cleaning system partition, it will try to install to the ROM update, but it will make the phone not boot unless boot image is flashed again.
- [ ] Check with more 3G variant's testers if they have specific problems which I did not see.
- [ ] Set SELinux to Enforcing if everything starts to be OK.
- [ ] Merge latests security updates.
- [ ] Start working on Android 8.0+ and Project Treble.