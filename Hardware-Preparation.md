## Supported Wi-Fi Bulbs

* [ZemiSmart](http://s.click.aliexpress.com/e/pyqI62IG) RGB Wi-Fi Bulb
* AiLight Wi-Fi Bulb
* TuyaSmart Wi-Fi Bulb


## GPIO Pins

These lights has solder pads, so for connecting FTDI you should solder 4 _(actually 5)_ wires to them!
Connect the wires to you FTDI adapter using jumper wires. `TX` to `TX`, `RX` to `RX`, connect `GND` and `GPIO0` to ground and finally `3V3`. Once you plug your programmer to the computer the board will boot into flash mode. While you are flashing it you can remove the `GPIO0` connection. Upon reboot it will enter normal mode and you should see the debug messages in the screen. After flashing is done you can desolder these wires.

_Also there are [other way](https://www.hackster.io/news/ailight-esp8266-smart-bulb-flashing-jig-472afec4211f) to flashing it without soldering!_

![](https://d33wubrfki0l68.cloudfront.net/9654f974b900e4697de00702bcbaca502f55fb58/35646/post/ailight-hackable-rgbw-light-bulb/images/20170224_105810x.jpg)
![](https://d33wubrfki0l68.cloudfront.net/0f8f078ac33a8794620e5e679779773d5e0c957d/70b1f/post/ailight-hackable-rgbw-light-bulb/images/20170224_210528x.jpg)