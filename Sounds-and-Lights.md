# Sounds
## Speaker
![image of speaker's location](https://github.com/jisforjt/CLUE-Cutebot-CircuitPython/blob/master/docs/images/speaker400.png)
## playTone(_tone_, _duration_) ---------------------------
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
cutebot.playTone(294, 0.5)     # plays a C4 music note for half a second
cutebot.playTone(349, 1.0)     # plays a F4 music note for one second
cutebot.playTone(440, 2.2)     # plays a A4 music note for 2.2 seconds
```

***

# Lights
## Headlights
![image of speaker's location](https://github.com/jisforjt/CLUE-Cutebot-CircuitPython/blob/master/docs/images/headlights400.png)
## headlights(_whichLight_, _colors_) ---------------------------
Controls the two headlights.

### Parameters:
- **whichLight** (integer): there are four states to choose from 
    > - 0 = Sets both lights to off
    > - 1 = Sets left light only
    > - 2 = Sets right light only
    > - 3 = Sets both lights
- **colors** (array of three integers): RGB color that will be displayed 
    > - colors[0] = red
    > - colors[1] = green
    > - colors[2] = blue

### Examples:
```python
black = [0, 0, 0]
white = [255, 255, 255]
pink = [255, 192, 203]
red = [255, 0, 0]

cutebot.headlights(0, black)          # turns off the headlights
cutebot.headlights(1, pink)           # sets the left headlight to pink
cutebot.headlights(2, red)            # sets the right headlight to red
cutebot.headlights(3, [80, 255, 80])  # sets both headlights to a light green color
```

## Neopixels
![image of speaker's location](https://github.com/jisforjt/CLUE-Cutebot-CircuitPython/blob/master/docs/images/neopixels400.png)
## pixels(_whichLight_, _colors_) ---------------------------
Controls the two neopixels.

### Parameters:
- **whichLight** (integer): there are four states to choose from 
    > - 0 = Sets both lights to off
    > - 1 = Sets left light only
    > - 2 = Sets right light only
    > - 3 = Sets both lights
- **colors** (array of three integers): RGB color that will be displayed 
    > - colors[0] = red
    > - colors[1] = green
    > - colors[2] = blue

### Examples:
```python
black = [0, 0, 0]
white = [255, 255, 255]
pink = [255, 192, 203]
red = [255, 0, 0]

cutebot.headlights(0, black)           # turns off the headlights
cutebot.headlights(1, pink)            # sets the left neopixel to pink
cutebot.headlights(2, red)             # sets the right neopixel to red
cutebot.headlights(3, [80, 255, 80])   # sets both neopixels to a light green color
```

## lightsOff() ---------------------------
Turns off all headlights and neopixels.

### Parameters:
None

### Examples:
```python
cutebot.lightsOff()      # centers both servos.
```