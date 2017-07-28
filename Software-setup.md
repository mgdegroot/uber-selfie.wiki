## Kismet ##
### Building from source ###
Kismet might be available as a package but, when using plugins, it's easier to build from source so that plugins can be build against the correct kismet source tree.
* Dependencies:
    * 
* Download source package (release or dev) and unpack if needed:  
    * release: `wget https://www.kismetwireless.net/code/kismet-2016-07-R1.tar.xz`
    * dev: `git clone https://www.kismetwireless.net/git/kismet.git`
* cd in directory and configure:
    * `./configure --prefix=/usr/local --sysconfdir=/etc`
    * check if all dependencies are met and fix if required.
    * `make && make plugins && make restricted-plugins`
    * `make install && make plugins-install && make plugins-userinstall && make restricted-plugins-install && make restricted-plugins-userinstall`

## Ubertooth ##
