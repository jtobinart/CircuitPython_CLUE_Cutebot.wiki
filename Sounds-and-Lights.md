# Sounds
![](https://github.com/jisforjt/CLUE-Cutebot-CircuitPython/blob/master/docs/images/speaker400.png)
## playTone(tone, duration)
Plays a tone for a set duration from Cutebot's piezo speaker.

### Parameters:
* **tone** (int) - the _frequency_ of the tones/music notes you want to play
* **duration** (float) - the number of _seconds_ you want to play the tone


You can play around with different tones. Below are some commonly used tones.

tone | note
------------ | -------------
262 | C4
294 | D4
330 | E4
349 | F4
392 | G4
440 | A4
494 | B4

### Examples:
```python
playTone(294, 0.5)     # plays a C4 music note for half a second
playTone(349, 1.0)     # plays a F4 music note for one second
playTone(440, 2.2)     # plays a A4 music note for 2.2 seconds
```

***

# Lights