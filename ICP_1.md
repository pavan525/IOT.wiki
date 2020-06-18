The first ICP is about traffic signaling system with predefined time gaps.

**Components:**
1.3 different LED’s (Red, Yellow, Green)
2.3 Resistors of same value (680 ohms)
3.Connecting wires
4.Breadboard (for circuit connection)
5.Arduino UNO Board
6.Connector (to connect from Arduino board to PC)
7.PC installed with Arduino Software

![Basic circuit diagram](https://github.com/pavan525/IOT/blob/master/ICP_1/Connection_images/Circuit%20Diagram.PNG)![Connections](https://github.com/pavan525/IOT/blob/master/ICP_1/Connection_images/Circuit%20Connection.jpeg)

**Steps in circuit connection:**

Connect the positive end of Green LED to one end of resistor; the other end of resistor is connected to the 3rd pin of Arduino Board. The negative end of the LED is grounded to -ve end of breadboard with the help of connecting wire.

Connect the positive end of Red LED to one end of resistor; the other end of resistor is connected to the 4th pin of Arduino Board. The negative end of the LED is grounded to -ve end of breadboard with the help of connecting wire.

Connect the positive end of Yellow LED to one end of resistor; the other end of resistor is connected to the 5th pin of Arduino Board. The negative end of the LED is grounded to -ve end of breadboard with the help of connecting wire.

Connect the ground pin of Arduino board to the breadboard ground with the help of connecting wire.

Connect the Arduino board to PC with the help of USB connector for program compilation and output display. Even this cable is used as a power source for the Arduino.

Program code is written defining the required inputs and outputs in the Arduino software. Run the code to check for the errors. Once compilation is completed, dump the code into Arduino board to check for output.

If we have connected Red LED starts blinking first. After few seconds RED LED turns off and yellow LED blinks. Then after yellow LED turns off and green LED will start blinking. This process continues.

**Output:**

![OUTPUT1](https://github.com/pavan525/IOT/blob/master/ICP_1/Connection_images/Output%201.jpeg)
![Output2](https://github.com/pavan525/IOT/blob/master/ICP_1/Connection_images/Output%202.jpeg)
![Output3](https://github.com/pavan525/IOT/blob/master/ICP_1/Connection_images/Output%203.jpeg)

