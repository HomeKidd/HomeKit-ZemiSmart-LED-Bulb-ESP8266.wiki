Welcome to the  HomeKit LED Bulb wiki!

[![Donate](https://img.shields.io/badge/Donate-PayPal-green.svg)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CEYEK69ZYG69S&source=url)<br/>

[![Instagram URL](https://img.shields.io/twitter/url/https/www.instagram.com/homekidd?label=Follow&logo=instagram&style=social)](https://www.instagram.com/homekidd) [![FaceBook URL](https://img.shields.io/twitter/url/https/www.facebook.com/HomeKiid?label=Like&logo=facebook&style=social)](https://www.facebook.com/HomeKiid) [![YouTube URL](https://img.shields.io/twitter/url/https/www.youtube.com/channel/UCkqC_6j1uyYVv7SO3jPe7KA?label=Follow&logo=youtube&style=social)](https://www.youtube.com/channel/UCkqC_6j1uyYVv7SO3jPe7KA)
------

## Supported Wi-Fi Bulbs

* [ZemiSmart](http://s.click.aliexpress.com/e/pyqI62IG) RGB Wi-Fi Bulb
* AiLight Wi-Fi Bulb
* TuyaSmart Wi-Fi Bulb



## Basic information
***


* WS2812B LEDs are have _much higher power usage_ over a certain distance - **18 Watts max** (~3.5 Amps @ 5V for 60 LED / meter strips) **per meter!** The max rating is assuming all the LEDs are on full white, usually the actual current for colorful design is about 1/3 to 1/2 the max current. **A good power supply such as a 5V 10A supply is key!** For 5 meters of 30 LED/meter strip the recommended power supply is DC5V 10A!
<br/>
<br/>

* **Maximum number of LEDs are limited to 300 LEDs.** This could be 10 meters of length using 30 LED/meter WS2812B strips. Below that number any length everything should work properly! <br/>
<br/>
<br/>


* This code provides a **reset** solution. If something goes wrong, You can reset the module to factory settings!
 The Wi-Fi and HomeKit configuration will be reseted. Single pressing the button will turn the LED ON / OFF. Visit [Setup](https://github.com/HomeKidd/Homekit-WS2812B-controller/wiki/Setup#reset) page for more information.
<br/>
<br/>

* The WS2812B i2s library uses hardware I2S, so output pin is `GPIO3` and cannot be changed. On some ESP8266 such as the Wemos D1 mini, `GPIO3` is the same pin used for serial comms.
<br/>
<br/>

[![](http://img.youtube.com/vi/TG9xq7ith0k/0.jpg)](http://www.youtube.com/watch?v=TG9xq7ith0k "Demo Video")

------
[![paypal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CEYEK69ZYG69S&source=url)<br/>