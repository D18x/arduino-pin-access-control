PIN-Based Access Control System

Arduino Uno R3 | Tinkercad Simulation | Practical Implementation

1. Project Overview

The PIN-Based Access Control System is an Arduino-based security project designed to control access to a secured door using a keypad and password verification.

The system allows authorized users to unlock the door by entering a valid PIN. It also includes an administrator mode, security protection, an alarm system, and a temporary lockout mechanism to prevent unauthorized access.

The project was successfully simulated using Tinkercad and successfully implemented in real life using physical hardware components.

2. Project Objectives

- Develop a secure PIN-based access control system.
- Control door locking and unlocking using a servo motor.
- Provide user feedback through an LCD.
- Detect unauthorized access attempts.
- Implement different security modes.
- Record system events through the Serial Monitor.
- Combine hardware components and Arduino programming in a practical application.

3. Hardware Components

Component| Quantity| Purpose
Arduino Uno R3| 1| Main controller
4×4 Matrix Keypad| 1| PIN entry
Servo Motor| 1| Door lock mechanism
16×2 LCD| 1| Display messages
Piezo Buzzer| 1| Audio alerts
Green LED| 1| Access granted indicator
Red LED| 1| Security warning indicator
Resistors (1 kΩ)| 2| LED current limiting
Connecting Wires| As needed| Circuit connections

4. System Features

4.1 User Access

- The default user PIN is "1234".
- The user enters the PIN using the matrix keypad.
- Pressing "#" submits the entered PIN.
- If the PIN is correct, the servo motor unlocks the door.
- The door automatically locks again after 3 seconds.

4.2 Administrator Access

- The administrator PIN is "9999".
- The administrator can activate or deactivate Protected Mode.
- Entering the administrator PIN while an intrusion alarm is active clears the alarm.

4.3 Normal Mode

In Normal Mode:

- Users can access the system using the correct PIN.
- Incorrect PIN attempts are counted.
- After three consecutive incorrect attempts, the system activates a temporary lockout for 10 seconds.
- Access is restricted during the lockout period.

4.4 Protected Mode

Protected Mode provides an additional security level:

- A single incorrect PIN attempt triggers an intrusion alarm.
- The alarm continues until the administrator enters the correct PIN.
- The administrator can deactivate Protected Mode.

4.5 Alarm and Indicators

- The green LED indicates successful access.
- The red LED indicates a security warning.
- The buzzer provides audible alerts.
- In Protected Mode, the alarm repeats at approximately 1.5-second intervals.

4.6 LCD Display

The 16×2 LCD provides system information, including:

- PIN entry prompts.
- Access granted or denied messages.
- Normal Mode and Protected Mode status.
- Temporary lockout notifications.
- Security alarm notifications.

4.7 Serial Monitor Logging

The Serial Monitor operates at 9600 baud and displays system events, allowing the developer to monitor access attempts and security-related activities.

5. Pin Connections

Component| Arduino Pin
Keypad Rows| D2–D5
Keypad Columns| D6–D9
Servo Signal| D10
Buzzer| D11
Green LED| D12
Red LED| D13

LCD Connections: The LCD uses a 16×2 display. Its exact pin connections depend on whether the physical display uses an I2C or Parallel interface. The wiring documented here should match the actual implemented circuit.

6. Software and Libraries

- Arduino IDE
- Tinkercad Circuits
- C/C++ for Arduino

Required libraries:

- "Keypad.h"
- "Servo.h"
- "LiquidCrystal.h" for a Parallel LCD, or the appropriate I2C LCD library for an I2C display.

The system uses "millis()" for non-blocking timing operations, allowing security functions and system responses to operate without unnecessary delays.

7. System Operation

1. The system starts and initializes its hardware components.
2. The LCD displays the access prompt.
3. The user enters a PIN through the keypad.
4. Pressing "#" submits the PIN.
5. The Arduino checks the entered PIN.
6. If the PIN is correct, the servo unlocks the door.
7. If the PIN is incorrect, the system applies the security rules according to the active mode.
8. The LCD, LEDs, and buzzer provide appropriate feedback.
9. System events are recorded through the Serial Monitor.

8. Implementation and Testing

The project was completed through two successful implementation environments:

Simulation

- The circuit was simulated using Tinkercad.
- The system components and access control functions were tested in the simulation environment.

Practical Implementation

- The system was successfully implemented using real electronic hardware.
- The physical components were connected to the Arduino Uno R3.
- The access control and security functions were successfully implemented.

9. Project Results

The project successfully demonstrates an integrated access control system with user authentication, administrator privileges, automatic door locking, security monitoring, and intrusion detection.

The successful simulation and practical implementation demonstrate the ability to translate an embedded systems design into a functioning hardware project.

10. Technologies Used

- Arduino Uno R3
- Embedded C/C++
- Matrix Keypad
- Servo Motor
- LCD Display
- LED Indicators
- Piezo Buzzer
- Tinkercad Circuits

11. Training Information

Field| Details
Student Name| Joud Turki Alhurish
University ID| 202205960
Major| Computer Networks and Communications Systems Engineering
Training Organization| Hail Region Development Authority
Department| General Administration of Institutional Excellence
Academic Supervisor| Nada Sidahmed
Field Supervisor| Eng. Saad Saud Al-Bati
Training Start Date| June 28, 2026
Training End Date| January 7, 2027

12. Project Status

Successfully Completed

The project was successfully simulated using Tinkercad and implemented in real life using physical electronic components.

---

This project was developed as part of the practical training program at the Hail Region Development Authority.
