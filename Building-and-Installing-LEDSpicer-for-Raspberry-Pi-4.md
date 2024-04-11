### Assumptions
* Updated OS supporting C++11
* Updated libraries
* Installation directories:
* * `prefix=/usr`
* * Configs are located in `/etc`

**If you are using a device like Batocera you must use another install like the latest version of RasPi OS**

_These assumptions are for this example, please adjust the values for your system, you can use any place you find convenient for your prefix and etc directories._

### Needed programs and libraries

**Essential:**

* `build-essential` (with a C++11 compiler)
* `pkg-config`
* `autoconf` (autotools)
* `libtool` (name may differ for other distributions)
* `aclocal`

_Note: Distros may or may not install these programs by default. If not, refer to the error/solution section._


**Libraries:**

* `libusb-1.0`
* `tinyxml2 6.0`
* `libpthread-stubs0-dev`
* ``libpulse-dev` (for PulseAudio plugin)`
* `libasound2-dev `(for AlsaAudio plugin)
* `libpigpio-dev` (for RaspberryPi plugin)

Debian/Ubuntu-based systems can install them using:

`sudo apt install build-essential pkg-config libtool libtinyxml2-dev libusb-1.0-0-dev libpthread-stubs0-dev libasound2-dev -y
# optional for pulseaudio plugin:
sudo apt install libpulse-dev -y
# optional for raspberry GPIO plugin:
sudo apt-get install pigpio`

## Compiling

***

### Get the code

Two options

1.(recommended) git
> You will need git
> `sudo apt install git -y && git clone https://github.com/ZaviiNet/LEDSpicer.git`

2.download the tar.gz file and decompress

_It is up to you, both ways will retrieve the same code._

## Prepare tools

1.Run autogen to generate configure script.

`cd LEDSpicer # (or whatever the name you used to get the source code)
./autogen.sh`

2. Then run configure, the prefix and systconf can be other directories. I just used the most common ones. You will need to add here any LED controller hardware you want to include (you can add multiple controllers):

* `--enable-nanoled` Enables the output plugin nanoled [default=no]
* `--enable-pacdrive` Enables the output plugin pacdrive [default=no]
* `--enable-pacled64` Enables the output plugin pacled64 [default=no]
* `--enable-ultimateio` Enables the output plugin ultimateio [default=no]
* `--enable-ledwiz32` Enables the output plugin ledwiz32 [default=no]
* `--enable-howler` Enables the output plugin WolfWare Tech Holder [default=no]
* `--enable-raspberrypi` Enables the output plugin RaspberryPi GPIO (only on That platform) [default=no] - **This is broken for 6.0 awaiting fix **
* `--enable-adalight` Enables the output plugin Adalight [default=no]

> For more details, run `./configure --help`

Run:

`./configure CXXFLAGS='-g0 -O3' --prefix=/usr --sysconfdir=/etc`

**Don't forget to add the devices here.** 
> Example: `./configure CXXFLAGS='-g0 -O3' --prefix=/usr --sysconfdir=/etc --enable-pacled64 --enable-adalight `

If you get an error, go back to step #1 and check you don't missed anything, _Open an issue or tag me in the LEDSpicer Discord_

3. Then compile with:
`make`

### Installing

***

Run:
`sudo make install`

4. Set rights for normal users (this step is optional if you want to run as root, root already have access to the USB and inputs):

Add your user to users and input groups:
`sudo usermod -a -G users user #replace user with your username
sudo usermod -a -G input user #replace user with your username`

5. Copy 21-ledspicer.rules rules file.

`sudo cp /usr/share/doc/ledspicer/examples/21-ledspicer.rules /etc/udev/rules.d/
sudo chmod 744 /etc/udev/rules.d/21-ledspicer.rules
sudo udevadm control --reload-rules && udevadm trigger`

6.Copy and edit config
`sudo cp /usr/share/doc/ledspicer/examples/ledspicer.conf /etc`

_After this you will be all set, to test the program run this:_

`ledspicerd -v`

For Batocera you will need to run the [batoceraCopy.sh](https://github.com/ZaviiNet/LEDSpicer/blob/development/custom.sh) , You may need to `sudo chmod +x batoceraCopy.sh` to run this script, this will gzip the compiled files ready to copy to /userdata/system/

Once on Batocera you need to do the following:

1. Place the extension_ledspicer.tar.gz in the /userdata/system folder (Do Not extract)
2. place this file in the same directory [custom.sh](https://github.com/ZaviiNet/LEDSpicer/blob/development/custom.sh)  You will need to `chmod+x custom.sh` so it will run.

Then reboot with `reboot` command.
This script will run on startup replacing the old installed version of ledSpicer with this new version

You can now use the updated version of ledSpicer without updating the core Batocera system.
