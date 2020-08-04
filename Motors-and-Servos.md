# Motors
![Image of the speaker's location](https://github.com/jisforjt/CLUE-Cutebot-CircuitPython/blob/master/docs/images/motors400.png)
## motors(_leftSpeed_, _rightSpeed_) ---------------------------
Set Cutebot's motor speeds. Once the speed is set, the motors won't stop until they are set to zero, or the Cutebot is turned off. Motor speeds range from -100 to 100. Positive numbers drive the motors forward and negative numbers drive them backward. (Speed: minimum = -100, stop = 0, and maximum = 100)

### Parameters:
* **leftSpeed** (int) - speed of the left motor
* **rightSpeed** (int) - speed of the right motor

### Examples:
```python
cutebot.motors(50, 20)      # sets Cutebot's motors so it turns right slowly
cutebot.motors(20, 50)      # sets Cutebot's motors so it turns left slowly
cutebot.motors(40, -40)     # sets Cutebot's motors so it spins clockwise slowly
cutebot.motors(-100, 100)   # sets Cutebot's motors so it spins counter-clockwise quickly
cutebot.motors(-50, -50)    # sets Cutebot's motors so it backs up at about half speed
```

## motorsOff() ---------------------------
Turns off both motors by setting them to zero.

### Parameters:
None

### Examples:
```python
cutebot.motorsOff()      # Stops Cutebot's motors
```

***

# Servos
![image of speaker's location](https://github.com/jisforjt/CLUE-Cutebot-CircuitPython/blob/master/docs/images/servos400.png)
## servos(_whichServo_, _angleInDegrees_) ---------------------------
Set the servos' angles in degrees. The maximum default angle is 180 degrees. Check your servos and set `cutebot.servoMaxAngleInDegrees =` your servos' maximum angle, if needed. (Angle: minimum = 0 and maximum = `cutebot.servoMaxAngleInDegrees`)

### Parameters:
- **whichServo** (integer): there are three states to choose from 
    > - 1 = S1 Servo (0x05)
    > - 2 = S2 Servo (0x06)
    > - 3 = S1 and S2 Servos

### Examples:
```python
cutebot.servoMaxAngleInDegrees = 120     # This is **ONLY required** if you servos' maximum angle is not 180.

cutebot.servo(1, 45)                     # Set servo 1 to 45 degrees
cutebot.servo(2, 90)                     # Set servo 2 to 90 degrees
cutebot.servo(3, 120)                    # Set both servos to 120 degrees
```

## centerServos() ---------------------------
Sets both servos to the center of your servoMaxAngleInDegrees value. By default, servoMaxAngleInDegrees is set to 180 degrees. This is very useful when installing servo horns.

### Parameters:
None

### Examples:
```python
cutebot.centerServos()      # Centers both servos.
```