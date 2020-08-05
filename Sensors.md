# Senors 
## Expansion Pins
![Image of the speaker's location](https://github.com/jisforjt/CLUE-Cutebot-CircuitPython/blob/master/docs/images/p-pins400.png)
## getP1() ---------------------------
Reads the P1's _S_ pin and sends the value back. This is an analog pin and the value that is read will be between 0 and 65535. This range can be converted to volts. Visit Adafruit's [_Circuitpython Essentials_](https://learn.adafruit.com/circuitpython-essentials/circuitpython-analog-in) guide to learn more.

### Parameters:
None

### Examples:
```python
pvalue = cutebot.getP1()      # sets the variable _pvalue_ equal to value of P1's _S_ pin at that moment
print(cutebot.getP1())        # prints the value of P1's _S_ pin at that moment

```

## getP2() ---------------------------
Reads the P2's _S_ pin and sends the value back. This is an analog pin and the value that is read will be between 0 and 65535. This range can be converted to volts. Visit Adafruit's [_Circuitpython Essentials_](https://learn.adafruit.com/circuitpython-essentials/circuitpython-analog-in) guide to learn more.

### Parameters:
None

### Examples:
```python
pvalue = cutebot.getP2()      # sets the variable _pvalue_ equal to value of P2's _S_ pin at that moment
print(cutebot.getP2())        # prints the value of P2's _S_ pin at that moment

```

***

## Sonar
![Image of the speaker's location](https://github.com/jisforjt/CLUE-Cutebot-CircuitPython/blob/master/docs/images/sonar400.png)
## getSonar() ---------------------------
Emits a pulse and times how long it takes to hear it bounce back. The value that is returned is in centimeters (cm).

### Parameters:
None

### Examples:
```python
pvalue = cutebot.getSonar()      # sets the variable _pvalue_ equal to value  at that moment
print(cutebot.getSonar())        # prints the value of  at that moment

```

***

## Line Tracking
![Image of the speaker's location](https://github.com/jisforjt/CLUE-Cutebot-CircuitPython/blob/master/docs/images/trackers400.png)
## getTracking() ---------------------------
Reads the line tracking senors and returns two values. One for each sensor: left and right. The values returned are either _True_ when the sensor over very dark color or _False_ when over a very light color.

### Parameters:
None

### Examples:
```python
leftd, rightd = cutebot.getSonar()      # sets the variable _leftd_ and _rightd_ equal to sensors states at that moment
print(cutebot.getSonar())               # prints the sensors states at that moment

```