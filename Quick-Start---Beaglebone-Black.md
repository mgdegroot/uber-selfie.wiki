Make a 8GB SD card available, but make sure it's not mounted. Get devicename via `dmesg | tail` or simply look in `/dev/` pseudo filesystem for a mmcblk device.  
If it is the only card inserted it should be `/dev/mmcblk0`.  
********Get this wrong and you'll probably be at least a little bit annoyed at some point later on...  
Do not copy and paste before verifying the correct device.********

* Get the OS (newest stable versions at 2017-07-29)  
[Debian for beaglebone  black](http://beagleboard.org/latest-images)

```bash
wget https://debian.beagleboard.org/images/bone-debian-8.7-iot-armhf-2017-03-19-4gb.img.xz
tar xvJf bone-debian-8.7-iot-armhf-2017-03-19-4gb.img.xz
dd if=bone-debian-8.7-iot-armhf-2017-03-19-4gb.img of=/dev/mmcblk0 bs=2M
```

* Optionally install to EMMC (faster and more reliable)  
  If you want it to be flashed to the EMMC storage follow these steps (as root):
    * Mount SD boot partition and edit file `uEnv.txt` change  
    `#cmdline=init=/opt/scripts/tools/eMMC/init-eMMC-flasher-v3.sh` to
    `cmdline=init=/opt/scripts/tools/eMMC/init-eMMC-flasher-v3.sh` with editor or sed:
    
        ```bash
        mkdir /mnt/mmc_p1 && mount /dev/mmcblk0p1 /mnt/mmc_p1
        sed -i '#cmdline=init=/opt/scripts/tools/eMMC/init-eMMC-flasher-v3.sh/cmdline=init=/opt/scripts/tools/eMMC/init-eMMC-flasher-v3.sh/' /mnt/mmc_p1/boot/uEnv.txt 
        ```
* Place SD card in Beaglebone and plug in USB cable from computer
* In case of EMMC install:
    * give it some time to complete the flashing
    * remove SD card and reboot (powercycle) when done
* Blue leds should flash when active.

* Check whether USB networking comes up. Recheck SD card preparation steps above if not.  
    `ip link`  
    If all is working a network interface with `192.168.7.1` (or `.6.1`) will be available.
* SSH into host (user `debian`, password `temppwd`) to add a new user and remove default user:  
    ```bash
    ssh debian@192.168.1.2
    sudo su
    adduser sniffer
    usermod -aG wheel sniffer
    exit
    logout
    ```
* (optional) Authorize host using `ssh-copy-id sniffer@192.168.7.2` so that no password is needed.
* SSH in again:
    ```bash
    ssh sniffer@192.168.7.2
    sudo su
    deluser debian
    ```
* (optional) remove password requirement for `sudo`:  
    `sudoedit /etc/sudoers`  
    add line: `%wheel   ALL=NOPASSWD: ALL`  
    (make sure nothing below this line overrides it)

[Kismet release](https://www.kismetwireless.net/download.shtml)

`wget https://www.kismetwireless.net/code/kismet-2016-07-R1.tar.xz`

[Libbtbb](https://github.com/greatscottgadgets/libbtbb/releases/)
`wget https://github.com/greatscottgadgets/libbtbb/archive/2017-03-R2.tar.gz -O libbtbb-2017-03-R2.tar.gz`


[Ubertooth](https://github.com/greatscottgadgets/ubertooth/releases)
`wget https://github.com/greatscottgadgets/ubertooth/releases/download/2017-03-R2/ubertooth-2017-03-R2.tar.xz`