Fancontrol.py has been included with the releases for a while now and more recently has been set to automatically run. 
The script simply monitors CPU temperature and changes the PWM(Pulse width modulation) frequency of GPIO pin 12. If the temperature is above 40.5 C the PWM frequency increases and if the temperature is below 39.5 it decreases.


To make use of this PWM signal you will need some additional equipment. Essentially an amplifier is needed to increase the power since the GPIO pins cannot run a fan on there own. In this case we use a transistor and a resistor. The transistor is a switch that controls the flow of current from the collector to the emitter when power is applied to the base pin. The resistor is needed to limit current from the GPIO pin and the base pin of the transistor. 

More information is available in the following links. 

http://www.robotroom.com/PWM5.html
https://www.reddit.com/r/stratux/comments/4qo0r3/pwm_fan_control_howto_guide/?



