# Getting Started
![labeled image of cutebot](https://github.com/jisforjt/CLUE-Cutebot-CircuitPython/blob/master/docs/images/labels400.png)

## Installation
Follow Adafruit's [CLUE Overview](https://learn.adafruit.com/adafruit-clue) instructions under _CircuitPython on CLUE_. During the installation process, you will download the latest _library bundle_ and transfer several libraries to the CLUE. Transfer them and the dependencies listed in the repository's README.md file. Download this repository and copy _jisforjt_cutebot_clue.mpy_ on to your CIRCUITPY drive. The _.mpy_ version of the files uses a fraction of the memory and is the recommended format.

## Importing
The Cutebot has a variety of features that complement the CLUE board. This wiki will help you learn how to use them using the cutebot.py library. When you want to use CLUE's features, access them by importing clue from cutebot and clue as shown below:

```python
from jisforjt_cutebot_clue import cutebot, clue
```

> ### Why, you might ask?
> The clock setting for the i2c or IIC connection that Cutebot and CLUE use to talk is too fast normally for Cutebot. The CLUE's i2c clock speed has been slowed down to a quarter of its normal speed. Unfortunately, there isn't an easy way to do this outside of the adafruit_clue library. A copy of the adafruit_clue library has been made and is assessable through the cutebot library. The touch features in this version of adafruit_clue library have been disabled because we use those pins for some of Cutebot's features.

## Learning to use the cutebot Library
There are a variety of functions you can use to access Cutebot's features. These functions are broken up into groups. 
* [Sounds and Lights](https://github.com/jisforjt/CLUE-Cutebot-CircuitPython/wiki/Sounds-and-Lights)
* [Motors and Servos](https://github.com/jisforjt/CLUE-Cutebot-CircuitPython/wiki/Motors-and-Servos)
* [Sensors](https://github.com/jisforjt/CLUE-Cutebot-CircuitPython/wiki/Sensors)