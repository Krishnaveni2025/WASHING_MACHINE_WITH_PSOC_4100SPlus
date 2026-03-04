# WASHING_MACHINE_WITH_PSOC_4100SPlus
GOAL: Alternate the motor rotation direction at every 1sec and 5sec‒ Run motor for 5sec -> Halt for 1Sec -> Run the motor in reverse direction for 5 sec → Halt for 1Sec → Run the motor in reverse direction for  5 sec → ..
Milestone 1: Setup a timer to generate PWM signal to drive a motor
-> Configure the PWM output to pin P1.2 to generate a 1KHz signal with a duty cycle of 50%
-> Connect the PWM signal from pin P1.2 to the EN pin of the motor driver. Additionaly, use two GPIO pins to control IN1, IN2 and demonstrate that the motor is rotating.

Milestone 2: Setup a second timer to generate 5 sec delay.
-> Configure a timer module with an interrupt feature to trigger a terminal count (TC) interrupt every 5 seconds.
-> In the timer interrupt handler function, implement logic to HALT the motor by driving IN1=IN2=0 and wait for reasonable amount of time using software delays.
(Use your judgement to decide what constitutes reasonable time)
-> Start a third timer that generates an interrupt after 1 second (see next milestone)

Milestone 3: Setup a third timer to generate 1 second delay
-> Configure a timer module with an interrupt feature to trigger a terminal count (TC) interrupt every 1 second by setting up the clock appropriately.
-> After the 1 second timer expires, change the motor's direction of rotation and restart the 5 second timer, creating a looping sequence between the 1 second and 5 second timers.

Milestone 4: Show direction of rotation with LED
-> Glow LED1 when motor is rotating in clockwise direction, glow LED2 whenn motor is rotating in anticlockwise direction.
