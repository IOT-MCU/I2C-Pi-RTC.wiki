Welcome to the I2C-Pi-RTC wiki!
# Description
This is the best battery-backed real time clock (RTC) you can get that allows your Raspberry Pi project to keep track of time if the power is lost. Perfect for data-logging, clock-building, NTP servers, time-stamping, timers and alarms, etc. Equipped with a genuine DS3231 RTC, it works great with the Raspberry Pi and has native kernel support.<br>
Works perfectly with any Raspberry Pi (or similar single board linux computer) including the Pi 1, Pi 2, Pi 3, Pi Zero, A+, B+ etc.
# Hardware
1.Any Raspberry pi you have<br>
2.I2C Pi RTC<br>
# Hardware connection
Just plug your IIC Pi OLED on your pi will ok.<br>
![](https://github.com/IOT-MCU/I2C-Pi-RTC/blob/master/picture/I2C%20Pi%20RTC%20v1.0.JPG)
# Usage
## Enable I2C Interface
You can refer [here](https://www.raspberrypi-spy.co.uk/2014/11/enabling-the-i2c-interface-on-the-raspberry-pi/).
# Set RTC Time
You can add support for the RTC by adding a device tree overlay. Run<br>
`sudo nano /boot/config.txt`<br>
to edit the pi configuration and add whichever matches your RTC chip:<br>
`dtoverlay=i2c-rtc,ds3231`<br>
to the end of the file<br>
![](https://github.com/IOT-MCU/I2C-Pi-RTC/blob/master/picture/I2C%20Pi%20RTC%20v1.0.png)<br>
Save it and run sudo reboot to start again. Log in and run `sudo i2cdetect -y 1` to see the UU show up where 0x68 should be<br>
![](https://github.com/IOT-MCU/I2C-Pi-RTC/blob/master/picture/I2C%20Pi%20RTC%20v1.0_1.png)<br>
Disable the "fake hwclock" which interferes with the 'real' hwclock<br>

`sudo apt-get -y remove fake-hwclock`<br>
`sudo update-rc.d -f fake-hwclock remove`<br>
`sudo systemctl disable fake-hwclock`<br>
![](https://github.com/IOT-MCU/I2C-Pi-RTC/blob/master/picture/I2C%20Pi%20RTC%20v1.0_2.png)<br>
Now with the fake-hw clock off, you can start the original 'hardware clock' script.<br>

Run **sudo nano /lib/udev/hwclock-set** and comment out these three lines:<br>

`#if [ -e /run/systemd/system ] ; then`<br>
`# exit 0`<br>
`#fi`<br>
![](https://github.com/IOT-MCU/I2C-Pi-RTC/blob/master/picture/I2C%20Pi%20RTC%20v1.0_3.png)<br>
Also comment out the two lines<br>

`/sbin/hwclock --rtc=$dev --systz --badyear`<br>

and<br>

`/sbin/hwclock --rtc=$dev --systz`<br>
![](https://github.com/IOT-MCU/I2C-Pi-RTC/blob/master/picture/I2C%20Pi%20RTC%20v1.0_4.png)<br>
## Sync time from Pi to RTC
When you first plug in the RTC module, it's going to have the wrong time because it has to be set once. You can always read the time directly from the RTC with `sudo hwclock -D -r`<br>
![](https://github.com/IOT-MCU/I2C-Pi-RTC/blob/master/picture/I2C%20Pi%20RTC%20v1.0_5.png)<br>
You can see, the date at first is invalid! You can set the correct time easily. First run `date` to verify the time is correct. Plug in Ethernet or WiFi to let the Pi sync the right time from the Internet. Once that's done, run `sudo hwclock -w` to write the time, and another `sudo hwclock -r` to read the time<br>
![](https://github.com/IOT-MCU/I2C-Pi-RTC/blob/master/picture/I2C%20Pi%20RTC%20v1.0_6.png)<br>
Once the time is set, make sure the coin cell battery is inserted so that the time is saved. You only have to set the time once

