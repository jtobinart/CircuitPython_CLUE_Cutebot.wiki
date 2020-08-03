# Welcome to the CLUE-Cutebot-CircuitPython wiki!
![labeled image of cutebot](https://github.com/jisforjt/CLUE-Cutebot-CircuitPython/blob/master/docs/images/labels800.png)

The Cutebot has a variety of features that complement the CLUE board. This wiki will help you learn how to use them using the cutebot.py library. When you want to use CLUE's features, access them by importing clue from cutebot.py as shown below:

```python
import cutebot
from cutebot import clue
```

## Why, you might ask?
The clock setting for the i2C or iiC connection that Cutebot and CLUE use to talk is too fast normally for Cutebot. We have to slow it down to a quarter of the speed. Secondly, we need to disable some features that we aren't going to use. Right now that is just the touch features.