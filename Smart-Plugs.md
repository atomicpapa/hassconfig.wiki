# Smart Plugs

### [Amazon Generic Energy Monitoring Smart Plugs](https://www.amazon.com/gp/product/B07LGSBFNJ/ref=ppx_yo_dt_b_asin_title_o04_s00?ie=UTF8&psc=1)

Flashed these with Tuya Convert "2.0" and installed Tasmota 6.6.0.  After flashing I used the following template in Configuration | Configure Other to configure them: 

```{"NAME":"AWP04L","GPIO":[57,0,0,131,157,134,0,0,21,17,132,56,0],"FLAG":0,"BASE":18}```

and the following needs to be entered in the Console to get the LEDs working properly:

```rule1 on power1#state=0 do backlog ledpower1 0; ledpower2 1 endon on power1#state=1 do backlog ledpower1 1; ledpower2 0 endon```

Next, I upgraded Tasmota in the Firmware Upgrade section

![](https://github.com/atomicpapa/hassconfig/raw/master/wikipics/EMP-02-MainMenu.png)    and click here...   ![](https://github.com/atomicpapa/hassconfig/raw/master/wikipics/EMP-02-FirmwareUpgrade.png)

and finally, in the Console enter ```setoption19 1``` for Home Assistant mqtt discovery to pick up the new sensor.

A special THANKS to Will aka [Tollbringer](https://github.com/SirRedZ) and Travis aka [DigiblurDIY](https://github.com/digiblur) for their help in setting this up.