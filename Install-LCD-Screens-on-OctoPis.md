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


# Configure Automatic Login
This section is custom to our group's application. The goal is to automatically login into the OS as the OctoPis wont be connected to mice, keyboards, or any other HIDs.

1. **Using Raspian Configuration**

   `sudo raspi-config`

   `Boot Options > Console > Autologin`

# Automatically Displaying WiFi IP Address
This section is custom to our group's application. The goal is to display the IP address on the LCD screen to inform any user of the connection status. Later versions of this program will provide more relevant information.




