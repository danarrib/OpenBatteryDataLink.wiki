The Sensor module is the core part of Open Battery Data Link. The main purpose of it is read the individual voltage of each battery cell, and transmit this information to the attached electronic (usually an autopilot system for RC model).

Arduino Pro Micro is an ideal choice for first time sensor module builders for a lot of reasons:
- It's dirt cheap. You can buy 5 modules for US$ 10 on Chinese suppliers
- It has 9 Analog input pins, so you can read up to 9 cell voltages, or 8 cell voltages and one current sensor.
- It's small and lightweight
- It's easy to program on computer since it has an USB port
- It has internal voltage regulator, so it can be directly powered from the balance lead (it uses the first two cells). Don't worry about power consumption, it's way too low to unbalance the battery pack significantly.

Arduino Pro Micro works on 5V, so you'll need to build a voltage divider circuit to make each cell reading be lower than this voltage. It's very simple to build a voltage divider using resistors. You'll need one voltage divider for each cell of the battery pack.

Here some schematics for a simple voltage divider:
![Simple voltage divider](https://i.imgur.com/jUpxcjn.png)

Just wire two resistors between positive and negative leads. The voltage between these two resistors are divided. How divided? It depends on the resistance value of each resistor. Two equal resistors will make the voltage be half of it's original value. So if you power this circuit with 4.20V, it'll drop it to 2.20V.

Using higher resistance resistors will make the circuit more efficient by throwing less energy away. I like to use 220k ohm resistors, and I have lots of it, so this is what I did:

## Sample Schematics (4-cell voltage only sensor)

![Schematics](https://i.imgur.com/yJPfDYq.png)

This is a 4-voltage divider board. Each cell voltage is measured from ground, so on a fully charged battery with every cell having 4.2V, the cell 1 reading will be 4.2V, the cell 2 will be 8.4V, and so on.

![4-cell voltage sensor](https://i.imgur.com/07vli9H.jpg)
![Back side](https://i.imgur.com/hBMRHUl.jpg)
![](https://i.imgur.com/u9Fo11g.jpg)

So, we have here 4 voltage dividers. According to the Ohms Law:
![Ohms Law](https://i.imgur.com/mVTjYul.png)

All the R2 resistors are 220k, so:
- 1st will divide voltage by 2 (Because R1 is 220k)
- 2nd will divide voltage by 3 (Because R1 is 440k)
- 3rd will divide voltage by 4 (Because R1 is 660k)
- 4th will divide voltage by 5 (Because R1 is 880k)

Considering that each Lipo cell can go up to 4.2V, each voltage divider will output at most:
- 1st: 2.10V (4.2 / 2)
- 2nd: 2.80V (8.4 / 3)
- 3rd: 3.15V (12.6 / 4)
- 4th: 3.36V (16.8 / 5)

Since max input voltage that Arduino can handle is 5V, we are good to go.

To figure out each cell voltage, we just need to do some math, just don't forget to subtract the previous cell voltage, otherwise we will get voltage for all cells in series:

`Cell voltage = (Sensor Voltage * Divider Scale) - Previous Sensor voltage`

Example:
- Cell 1: (2.10 * 2) - 0 = 4.20
- Cell 2: (2.80 * 3) - 4.20 = 4.20
- Cell 3: (3.15 * 4) - 8.40 = 4.20
- Cell 4: (3.36 * 5) - 12.6 = 4.20

You will need to adjust the Divider Scale in order to calibrate the voltage readings. Resistors have minor differences in resistance (up to 10% in some cases), and the internal arduino voltage regulator sometimes output less than 5v, so the voltage reference is not very reliable and each board will need different divider scales and voltage reference values.

On my particular case:

    // Sensor Setup
    float ReferenceVoltage = 4.55;    // Voltage that powers the Arduino Board (usually from it's voltage regulator)
    
    // Set the available analog pins for voltage monitoring (in the correct cell order)
    int CellsPins[] = {A0, A1, A2, A3};
    
    // Set the Voltage divider scale for each analog pin, according to the resistors used on each cell.
    float DividerScale[] = {2.25, 3.29, 4.315, 5.462};
