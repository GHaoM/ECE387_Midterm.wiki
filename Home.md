Welcome to the ECE387_Midterm wiki!
This page is going to help you to perfectly repeat my work and introduce you to displaying something on your device.
![0.96″ I2C OLED Display](https://www.makerlab-electronics.com/my_uploads/2017/07/1.3-I2C-OLED.jpg)

OLED is a tiny display screen, it makes you feel that you can create a cute thing with that.

This time, we are using a **128X64** OLED screen. The chip inside is **SSD1306**. You have to confirm that your chip is exactly the same with me. Other than that, it could cause errors with my code and setting.

My connection type is **IIC**. You can use SPI, but it may cause problems. I strongly suggest you to get to know the difference between these two connection types. Here is the useful URL:https://www.byteparadigm.com/applications/introduction-to-i2c-and-spi-protocols/

You also need to add some basic libraries to your environment: (**Adafruit_SSD1306.h**), (**Adafruit_GFX.h**).
These two libraries are necessary. You can choose to add by yourself or search that on the library manager and install them by single one click.

Other than, you may have problems during the working:

**1.Errors!**

![#error("Height incorrect, please fix Adafruit_SSD1306.h!");](https://img-blog.csdn.net/20161104171146713)

The wrong message means that the height of your screen cannot fit in with the default file.
The solution is to find the Adafruit_SSD1306 under the Adafruit_SSD1306 and open it.

![](https://img-blog.csdn.net/20161104171852386)

Find about the row 69 and remove the "//". The default setting is **SSD1306_128_32**. We only need **SSD1306_128_64**. So comment others. Like what I did in the picture.

**2.Address error of IIC module**

The address is highlighted
![](https://3.bp.blogspot.com/-MaEBiL7RaSA/WliP635-31I/AAAAAAAAw6o/-nTYSsTHKcYcbLFLHClzP2GCrXUn7r81ACLcBGAs/s1600/ESP32_oled_examplecode_edit1.png)

I made mistakes here and it wastes me time. You could check it in the order info or ask it.

**Connection picture**

![](http://www.ulisp.com/pictures/3j/dragon.jpg)

After setting up, you can go ahead to display something. My three examples could be helpful. Enjoy! 

**youTube Video for three examples**
   https://youtu.be/AyCGRreHdzg


