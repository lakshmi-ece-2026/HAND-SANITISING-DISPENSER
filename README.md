# HAND-SANITISING-DISPENSER
Project Description:
This project is an automatic hand sanitising dispenser that uses an ultrasonic sensor to detect a hand.
When a hand is detected, a DC motor is turned ON through a transistor to dispense sanitizer automatically. 
This system helps maintain hygiene and reduces physical contact.



Working Principle:
Working Principle
This project is an automatic sanitising dispenser controlled by an Arduino UNO. A manual slide switch is used to turn the circuit ON or OFF. 
When the switch is ON, the ultrasonic sensor detects the presence of a hand by measuring the distance. 
If the hand is within a 10CM, the Arduino sends a signal to the transistor, which acts as a switch to allow current from the 9V battery to the DC motor.
The motor then rotates to dispense sanitizer.
When the hand moves away or the switch is turned OFF, the motor stops running.
(When a hand comes near the ultrasonic sensor (distance less than 10 cm), the Arduino sends a signal to the transistor.
The transistor acts as a switch and turns ON the DC motor, which pumps the sanitizer. After a few seconds, the motor turns OFF.)


SIMULATION LINK:https://www.tinkercad.com/things/dJfsGE3UT3p-sizzling-jofo?sharecode=64MGIUOPdvXW2x25NyFnCZ11O0wJRQEU0kIFkp1IJVs

Author

R. Lakshmi
B.Tech Electronics and Communication Engineering (First Year)

