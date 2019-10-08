# Wi-Fi Setup
[![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CEYEK69ZYG69S&source=url)<br/>
You must configure wifi network before adding the accessory to HomeKit. To configure Wi-Fi settings, device generates its own Wi-Fi in AP mode. You must connect to it in order to setup your Wi-Fi network.  <br/>  <br/>  Simply take your iOS device, go to Setting -> Wi-Fi, and search for an SSID called **`HomeKid-`** followed by the module's MAC address and connect to it. For security reasons the AP is **password protected**!  <br/>  <br/> 
### Default AP password: _`12345678`_ 
 <br/>   Wait a few seconds until a web appears showing you all Wi-Fi networks that the device has found. Select yours, and enter password then click the **_Join button_**! The module will try to connect the selected Wi-Fi network, this will take a couple of seconds.  <br/>

_**Note:** If the given password is wrong, you can Reset the Wi-fi settings by holding the Reset button for 10sec_
 <br/> 
<br/>
<img src="https://github.com/HomeKidd/ESP8266-HomeKit-Dehumidifier/raw/master/images/XS-SpaceGray-P-2.PNG" width="350"> <br/> 

# HomeKit Setup

<br/>
In your iOS device, open Home App and follow normal steps to add a new accessory.<br/> Pairing setup takes about 30 seconds.

<br/><br/>
Default  HomeKit code is `217-84-676`.
<br/>
<br/>
Also You can scan this HomeKit QR code:

<br/>
<img src="https://github.com/HomeKidd/Homekit-WS2812B-controller/raw/master/Images/kkk_qrcode.png" width="200"> <br/>

<br/>

_**Note:** If pairing fails, you can unpower your device, repower it, and start HomeKit setup again (Wifi settings keep configured). After successful pairing the LED Bulb will flashing 3 times!_
 <br/> 

# Reset

### Resetting device to factory defaults <br/> 
The code has a Reset function in case of something goes wrong. Because this bulb doesn't have any button attached to it, i've added a software solution: in any 3rd party Homekit app (e.g.: EVE) theres a custom characteristic for resetting the Bulb to factory default. Simply just turn this `Reset` switch on, after 5 seconds the device will be resetted. <br/>

_**Note:** After switching Reset on the LED Bulb will flashing 5 times_
 <br/><br/>
All configured settings has been removed and device is restarting. This removes HomeKit and Wi-Fi settings, and your device will go to Access Point mode next time in order to reconfigure Wi-Fi.



### Reconnecting to Wifi network <br/>

If wifi network becomes unreachable, device will keep searching Wi-Fi automatically until it can connect again when Wi-Fi becomes available.


_**Note:** Resetting the accessory **may not** remove it from the Home app, you need to do it manually after resetting! Before resetting the LED Bulb will flashing 5 times, which indicates the start of Reset process!_
 <br/> 
<br/>

[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CEYEK69ZYG69S&source=url)