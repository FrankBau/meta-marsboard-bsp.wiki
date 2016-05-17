## PWM Access from command line

This is primarily a debugging aid.

Prerequisites: Linux up and running on MarS Board

Example: PWM4 routed to pin 1 on header J10 (iMX6 SD1_CMD pad).

### Export the PWM pin

    echo 0 > /sys/class/pwm/pwmchip3/export

Each pwmchip represents a single pwm device on the iMX6. There are 4 pwm devices pwmchip0 .. pwmchip3, so PWM4 is the last.

### Set Period and Duty Cycle

The values are in ns, we set a period of 1 ms and a duty cycle of 200 µs:

    echo 1000000 >  /sys/class/pwm/pwmchip3/pwm0/period
    echo  200000 >  /sys/class/pwm/pwmchip3/pwm0/duty_cycle

### Enable the PWM pin

    echo 1 > /sys/class/pwm/pwmchip3/pwm0/enable 

If you connect a LED between header J10 pin 1 (SD1_CMD) and pin 2 (GND), it should be dimmed.
by changing the duty_cycle you may change the LED brightness.

### Shut down

To undo the effects, issue the following commands:

    echo 0 > /sys/class/pwm/pwmchip3/pwm0/enable 
    echo 0 > /sys/class/pwm/pwmchip3/unexport