### SOFTWARE PREPARATION
[![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CEYEK69ZYG69S&source=url)<br/><br/>
We have to install esptool.py on our Mac in order to be able to flash our ESP module. To work with esptool.py, you’ll need either Python 2.7, Python 3.4 or a newer Python installation on your system. We recommend using the latest Python version, so go to [Python’s website](https://www.python.org) and install it in your computer.

With Python installed, open a Terminal window and install the latest stable esptool.py release with pip:

```shell
pip install esptool
```

**Note:** _with some Python installations that command may not work and you’ll receive an error. If that’s the case, try to install esptool.py with:_


```shell
pip3 install esptool
python -m pip install esptool
pip2 install esptool
```
After installing, you will have esptool.py installed into the default Python executables directory and you should be able to run it with the command esptool.py. In your Terminal window, run the following command:

```shell
esptool.py
```

With esptool.py installed on your computer, you can easily flash your ESP8266 board with the firmware.

### Bin Files


At first you need to download three bin files [rboot.bin](https://github.com/HomeKidd/Homekit-WS2812B-controller/releases/download/v1.0.1/rboot.bin), [blank_config.bin](https://github.com/HomeKidd/Homekit-WS2812B-controller/releases/download/v1.0.1/blank_config.bin) and [main.bin](https://github.com/HomeKidd/HomeKit-ZemiSmart-LED-Bulb-ESP8266/releases/download/v1.0.1/main.bin). The rboot.bin contains the bootloader for the ESP8266 and the blank_config.bin in just a blank config file and main.bin contains the firmware. Now connect your device to your FTDI adapter in flash-mode.

#### Mirror links: <br/>
![GitHub tag (latest by date)](https://img.shields.io/github/v/tag/HomeKidd/HomeKit-ZemiSmart-LED-Bulb-ESP8266?color=yellow&label=Latest%20Release)<br/>
[rboot.bin](https://github.com/HomeKidd/Homekit-WS2812B-controller/releases/download/v1.0.1/rboot.bin)<br/>
[blank_config.bin](https://github.com/HomeKidd/Homekit-WS2812B-controller/releases/download/v1.0.1/blank_config.bin)<br/>
[main.bin](https://github.com/HomeKidd/HomeKit-ZemiSmart-LED-Bulb-ESP8266/releases/download/v1.0.1/main.bin)<br/>
<br/>
<br/>

### Putting Device Into Flash Mode

To enable ESP8266 firmware flashing GPIO0 pin must be pulled low while powering the device. Conversely, for a normal boot, GPIO0 must be pulled high or floating. Start in FLASH MODE

Go to the directory you made where you put the previously downloaded rboot.bin  blank_config.bin files (e.g Downloads)

Open the Terminal app. Click the Finder icon in your dock. Click Go. Click Utilities. Double-click Terminal. Change to the downloads directory.

You'll need an [USB TTL adapter](http://s.click.aliexpress.com/e/D43l1Z3w) for connecting to the ESP8266. If You using a Wemos D1 Mini only needed is a microUSB cable, the Wemos has TTL adapter built-in.


```shell
cd downloads
```

**Note:** _If You using an another library for storing the three .bin files, navigate into that library using ```cd``` command :_

Use esptool.py to flash your device. First we need to erase the flash:

```shell
esptool.py -p /dev/<your_ESPPort> erase_flash
```

Normally, your ESPPort will be something like /dev/cu.usbserial-`xxxxxx`. Then, set your device in flash-mode again, and flash the new firmware:

```shell
esptool.py -p /dev/cu.wchusbserial1420 --baud 115200 write_flash -fs 1MB -fm dout -ff 40m 0x0 rboot.bin 0x1000 blank_config.bin 0x2000 main.bin
```

[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CEYEK69ZYG69S&source=url)