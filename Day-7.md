**Raspberry Pi Server**

Step by step, how to setup a SpaceBrew server on RasPi from scratch.

1. Download [Raspbian OS](https://www.raspberrypi.org/downloads/raspbian/).
2. Download [Etcher](https://etcher.io/) to flash Raspbian on a micro-SD. Burn the SD and put it into the Raspberry.
3. Connect to the raspberry via a [serial cable](https://learn.adafruit.com/adafruits-raspberry-pi-lesson-5-using-a-console-cable/overview) and run **ifconfig** to find the IP. 
4. Run [raspi-config](https://www.raspberrypi.org/documentation/configuration/raspi-config.md) to enable SSH and setup the wifi credentials.
5. Install Netatalk:
   ```
   sudo apt-get update
   sudo apt-get install netatalk
   ```
   Use the raspberry password.
   On your mac go to the finder, press Command+K, connect to _afp://192.168.1.1_ (use your IP address instead).
4. [SSH](https://www.raspberrypi.org/documentation/remote-access/ssh/README.md) into the Raspberry from the terminal.
5. Copy MRHT
6. Install [Node.js](https://nodejs.org/en/): `sudo apt-get install node` and check that has been installed properly by running `node -v`
7. Install [Npm](https://www.npmjs.com/): `sudo apt-get install npm`
8. [cd](https://www.raspberrypi.org/documentation/linux/usage/commands.md) into the spacebrew-master folder and run: `npm install` to install the dependencies.
