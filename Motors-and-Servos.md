# Motors
![image of speaker's location](https://github.com/jisforjt/CLUE-Cutebot-CircuitPython/blob/master/docs/images/motors400.png)
## motors(_leftSpeed_, _rightSpeed_)
Changes the motor speed. (minimum: -100, stop = 0, and maximum = 100)

### Parameters:
* **leftSpeed** (int) - speed of the left motor
* **rightSpeed** (int) - speed of the right motor

### Examples:
```python
motors(50, 20)      # sets Cutebot's motors so it turns right slowly
motors(20, 50)      # sets Cutebot's motors so it turns left slowly
motors(40, -40)   # sets Cutebot's motors so it spins clockwise slowly
motors(-100, 100)   # sets Cutebot's motors so it spins counter-clockwise quickly
motors(-50, -50)    # sets Cutebot's motors so it backs up at about half speed
```

***

# Lights
## Headlights
![image of speaker's location](https://github.com/jisforjt/CLUE-Cutebot-CircuitPython/blob/master/docs/images/headlights400.png)
## headlights(_whichLight_, _colors_)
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

headlights(0, black)          #Turns off the headlights
headlights(1, pink)           #Sets the left headlight to pink
headlights(2, red)            #Sets the right headlight to red
headlights(3, [80, 255, 80])  #Sets both headlights to a light green color
```

## Neopixels
![image of speaker's location](https://github.com/jisforjt/CLUE-Cutebot-CircuitPython/blob/master/docs/images/neopixels400.png)
## pixels(_whichLight_, _colors_)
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

headlights(0, black)           #Turns off the headlights
headlights(1, pink)            #Sets the left neopixel to pink
headlights(2, red)             #Sets the right neopixel to red
headlights(3, [80, 255, 80])   #Sets both neopixels to a light green color
```

## lightsOff()
Turns off all headlights and neopixels.