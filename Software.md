  

* [Circuit Python 3.0.2](https://github.com/adafruit/circuitpython/releases/tag/3.0.2)  
* [adafruit_motor library folder](https://github.com/adafruit/Adafruit_CircuitPython_Bundle/releases/tag/20181005) - 10/5/2018 auto-release...I extracted the library and placed on the ItsyBitsy within the lib folder.

```
import board
import pulseio
from adafruit_motor import servo
 
# create a PWMOut object on Pin D11 (as discussed in HW section)
pwm = pulseio.PWMOut(board.D11, duty_cycle=2 ** 15, frequency=50)
 
# Create a servo object, my_servo.
my_servo = servo.Servo(pwm)

# Move the arm 10 degrees
my_servo.angle = 10

# Move the arm back
my_servo.angle = 0
```