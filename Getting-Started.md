# Getting Started
![labeled image of cutebot](https://github.com/jisforjt/CLUE-Cutebot-CircuitPython/blob/master/docs/images/labels400.png)

## Installation
Follow Adafruit's CLUE Overview instructions under CircuitPython on CLUE. During the installation process, you will download the latest library bundle and transfer several libraries to the CLUE. Transfer the dependencies listed above as well to the lib folder. Download this repository and copy _cutebot.mpy_ and _cutebot_adafruit_clue.mpy_ over to your drive CIRCUITPY. The _.mpy_ version of the files use a quarter to a third less memory.

## Importing
The Cutebot has a variety of features that complement the CLUE board. This wiki will help you learn how to use them using the cutebot.py library. When you want to use CLUE's features, access them by importing clue from cutebot.py as shown below:

```python
import cutebot
from cutebot import clue
```

> ### Why, you might ask?
> The clock setting for the i2c or IIC connection that Cutebot and CLUE use to talk is too fast normally for Cutebot. The CLUE's i2c clock speed has been slowed down to a quarter of its normal speed. Unfortunately, there isn't an easy way to do this outside of the adafruit_clue library. A copy of the adafruit_clue library has been made and is assessable through the cutebot library. The touch features in the new adafruit_clue library, named cutebot_adafruit_clue.py, have been disabled because we use those pins for some of Cutebot's features.

## Learning to use the cutebot Library
There are a variety of functions you can use to access Cutebot's features. These functions are broken up into groups. 
* [Sounds and Lights](https://github.com/jisforjt/CLUE-Cutebot-CircuitPython/wiki/Sounds-and-Lights)
* [Motors and Servos](https://github.com/jisforjt/CLUE-Cutebot-CircuitPython/wiki/Motors-and-Servos)
* [Sensors](https://github.com/jisforjt/CLUE-Cutebot-CircuitPython/wiki/Sensors)