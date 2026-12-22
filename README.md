# FPGA Driven Output Data for Interactive E-Learning Webapp 
This project sets up an interface for FPGA coursework development. The webapp was tailored for professors and students. A student programs a Nexys A7 FPGA board in VHDL, an Arduino reads the boards bit output, and a Python script stores it in a MySQL database. The webapp then compares it with the truth table the professor entered when creating the module.

This was my Computer Engineering Capstone project at Universidad Ana G. Mendez (UAGM), Gurabo PR. It has 2 parts:
- 6 VHDL labs
- E-Learning webapp where professors create lab modules and students submit their FPGA outputs

## How it Works?
<img width="1136" height="477" alt="image" src="https://github.com/user-attachments/assets/dd663177-d2d2-469b-9414-9259ae6d46e9" />

1. Student programs the FPGA following module instructions set by the professor
2. Student presses a button connected to the Arduino to read PMOD pins on FPGA sedning them over USB as text to webapp
3. Python script checks that the value is 8 bits, adds a timestamp and saves to MySQL
4. Webapp compares each output with the expected output set by professor
5. Depending on how many wrong answers the student got determines the grade

## Labs
| Lab | Topic | What it covers |
| --- | --- | --- |
| 1 | First Vivado project | Connecting a switch to an LED, constraints, and programming the board |
| 2 | Combinational logic | Gates |
| 3 | SR latch | 2 NOR gates |
| 4 | Multiplexer | 4-1 selection of 2-bit inputs |
| 5 | D flip-flop | Clocked logic and testbench |
| 6 | 4-bit ALU | 8 arithmetic and logic operations with testbench |

## Webapp
| Professors | Students |
| --- | --- |
| Register/log in | Register/log in |
| Create, edit, and delete modules | View and do modules |
| Upload a circuit image and enter the expected values in truth table style format | Send outputs from FPGA board |
| View grades for each student in class | View their own grade |

## Hardware
- Nexys A7-100T trainer FPGA board
- Arduino with atleast 8 digital pins and push button

## Software
- Windows machine
- Vivado 2024.1
- Arduino IDE
- Python 3
- MySQL

## Limitations
- Systems has only been tested in a local environment
- An administrator must assign professors and students to classes in MySQL
