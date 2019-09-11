The following instructions will guide you into the installation of a GPIO-based LCD screen on the Raspberry Pis used for OctoPrint (OctoPis)

# Installing LCD Drivers within OctoPi

1. **Install the latest version of [OctoPi](https://octoprint.org/download/) on you Pi**
   > **NOTE:**
   > * This guide has been tested with **OctoPi v.0.16.0**
   > * This guide works with the Adafruit 2.8" LCD (ILI9341), but other screens are supported

2. **Once installed, boot into the OctoPi OS**
   > **NOTE:**
   > * OctoPi is a headless OS, the GUI is not needed 

3. **After booting is completed, type the following in the terminal**
   ```
   cd ~
   wget https://raw.githubusercontent.com/adafruit/Raspberry-Pi-Installer-Scripts/master/adafruit-pitft.sh
   chmod +x adafruit-pitft.sh
   sudo ./adafruit-pitft.sh
   ```
   
   > **NOTE:**
   > * Adafruit has automated the entire installation process and consolidated [this guide](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-pitft-3-dot-5-touch-screen-for-raspberry-pi.pdf) for support

4. **Follow the prompts, selecting the proper LCD model and orientation**
   > **NOTE:**
   > * The program will reboot the Pi on its own!

# Configure Automatic Login
This section is custom to our group's application. The goal is to automatically login into the OS as the OctoPis wont be connected to mice, keyboards, or any other HIDs.

1. **Using Raspian Configuration**

   `sudo raspi-config`

   `Boot Options > Desktop / CLI > Console Autologin`

# Configure Keyboard Language to English (US)

`sudo raspi-config`

`Localisation Options > Change Keyboard Layout`

...work in progress

# Automatically Displaying WiFi IP Address
This section is custom to our group's application. The goal is to display the IP address on the LCD screen to inform any user of the connection status. Later versions of this program will provide more relevant information. We achieve this by modifying `.bashrc`

1. **Move to the root directory and create the `showip` script**
   ```
   cd ~
   sudo nano showip
   ```

2. **Place the following instructions in `showip`**
   ```
   clear
   echo Show WLAN IP
   ifconfig wlan0 | grep inet | awk '{ print $2 }'
   ```

3. **Modify `.bashrc` to include `showip`**
   
   1. Open the script to edit `sudo nano .bashrc`
   2. Scroll down to the bottom of the file and add `sh ./showip`
   3. Save and close!

4. **Reboot!**

---

# References
1. [Adafruit LCD Installation Guide](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-pitft-3-dot-5-touch-screen-for-raspberry-pi.pdf)
1. [Raspbian Headless Autologin](https://raspberrypi.stackexchange.com/questions/48241/auto-login-in-jessie-how)
1. [Modifying `.bashrc`](https://raspberrypi.stackexchange.com/questions/8734/execute-script-on-start-up)
1. [Displaying IP Address](https://learn.pimoroni.com/tutorial/raspberry-pi/finding-your-raspberry-pi)


