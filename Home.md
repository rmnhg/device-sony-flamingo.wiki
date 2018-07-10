Issues
======
- [ ] Camera (HAL) (working partially)
- [ ] WiFi MAC (using default addresses)
- [ ] Audio bugs (Double audio when changing ringer volume, music stops sometimes when playing music...)
- [ ] DTV on D2243 devices not supported
- [ ] Notification LED works but after a notification is cleaned, LED doesn't stop flashing.
- [ ] Compass
- [X] ~~Recovery (needs a script to load recovery from FOTA partition mmcblk0p18)~~ Now we can boot it with init.sh and Magisk external support is no longer needed
- [x] ~~NFC~~ Now works ok 😁
- [X] ~~Tethering (hotspot only working with no SIM)~~ It was a kernel problem (NETFILTER was not enabled). Now it is working fine.