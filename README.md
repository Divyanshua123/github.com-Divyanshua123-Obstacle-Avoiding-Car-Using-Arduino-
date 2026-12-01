# github.com-Divyanshua123-Obstacle-Avoiding-Car-Using-Arduino-
An autonomous robot car that detects obstacles and chooses a clear path on its own.

## How it works
- An ultrasonic sensor mounted on a servo scans the front, left and right.
- The Arduino Uno compares the distances and decides which way to turn.
- An L298N motor driver controls the wheel motors.
- RGB LEDs show the status: green for moving forward, red for stop or reverse.

## Components
Arduino Uno, HC-SR04 ultrasonic sensor, servo motor, L298N motor driver,
RGB LEDs, 2WD/4-motor car chassis, battery pack.

## My build and learning
- I assembled and wired the car myself and tested it on [floor / table / obstacle course].
- Changes I made: [e.g. adjusted the stopping distance, changed the LED behaviour].
- What I learned: how sensors, motor drivers and microcontroller code work together.

## Credit
Based on the open-source project by Circuit Digest.
Original repository: https://github.com/Circuit-Digest/Obstacle-Avoiding-Car-Using-Arduino
