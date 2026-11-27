# Operating an LED using a Pushbutton
This is my first experiment on Arduino, done digitally on Mokxi where the goal is to design a circuit and write the code for operating an LED using a pushbutton

# Components
- ESP32-C5
- Pushbutton
- LED
- Resistor (220 ohms)
- Connecting wires

# Software
- mokxi.com

# Programming language
- C++

# Concepts learned
- Use of GPIO pins and GND pin
- Circuit connection
- Application of digitalWrite() and digitalRead()
- Application of INPUT_PULLUP
- Use of conditional statements

# Circuit 
<img width="619" height="525" alt="image" src="https://github.com/user-attachments/assets/15d57447-da64-4454-8aed-9c79a3cc8a7c" />

# Code
<img width="308" height="278" alt="image" src="https://github.com/user-attachments/assets/e45d064f-d002-4ab7-8da4-e15f66392a77" />

# Working
In this experiment, the LED lights up when the Pushbutton is pressed and turns off when Pushbutton is released. 
It reads input from the Pushbutton which is LOW when pressed and HIGH when released. The inputs are then modified using conditional statements to get the desired output.

