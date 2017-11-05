The Open Battery Data Link is a very simple protocol, witch is intended to be compatible with any other transport protocol like UAVCAN, UAV Interconnect Bus (UIB) or just simple Serial Communication. It consists on only 2 messages: Battery Information and Protocol Version Information.

Sensor module should send messages at any baudrate that Flight Controller can handle, and at any interval it can. You must only be aware that pooling analog inputs too fast on some microcontrollers can lead to incorrect readings. On Arduino Pro Micro, 500ms pooling interval is good.

You also must notice that you can stack multiple sensor modules by connecting the TX lead of one to the RX lead of another. Sensor module will receive and accept data from other sensor module, and add it to it's own data, and be responsible to transmit it all to the next sensor module (or to the Flight Controller). So besides the analog input pooling interval, sensor module have other tasks to do, like sending other sensor's information forward.

## Battery Information

Battery information message is a 14-byte long, it always starts with the character "S" at the start of the message, then a 12-byte long data structure, and then the "E" character at the end of the message.

This is the data structure:

    typedef struct {
      uint8_t PackNumber;          // 1 byte (max value 255)
      uint8_t CellCount;           // 1 byte (max value 255)
      uint16_t PackVoltage;        // 2 bytes (2 decimal digits, max value 655.35)
      uint16_t HigherCellVoltage;  // 2 bytes (2 decimal digits, max value 655.35)
      uint16_t LowerCellVoltage;   // 2 bytes (2 decimal digits, max value 655.35)
      uint16_t TotalmAhUsed;       // 2 bytes (no decimal digits, max value 65535)
      uint16_t AmpsDraw;           // 2 bytes (2 decimal digits, max value 655.35)
    } BatteryPackInformation;

- PackNumber - The number of the battery pack that this message belongs to. It must be from 0 to 255.
- CellCount - The number of cells on this battery pack. Besides the max value is 255, the protocol restricts it do 16.
- PackVoltage - The entire battery pack voltage. It's a integer number from 0 to 65535, but it must be divided by 100 since it have 2 decimal places.
- HigherCellVoltage - The voltage of the most charged cell in the battery pack. Last two digits are decimal places so it must be divided by 100.
- LowerCellVoltage - The voltage of the least charged cell in the battery pack. Last two digits are decimal places so it must be divided by 100.
- TotalmAhUsed - The total mili ampere hour consumed from the battery pack. It always starts with 0 and increase as the battery is being used.
- AmpsDraw - The amount of current being used on the exact moment of measurement. It have two decimal places, so this number must be divided by 100.

## Version Information

Open Battery Data Link Version Message should be sent on the serial stream from time to time to allow the flight controller to be aware of the correct version of the sensor module protocol. It's a low priority message so you can send it with very low frequency (something like each 10 seconds, even more).

It's 8 byte long. Always starts with "VER", then 4 bytes to represent the protocol version, then "E" character to mark the end of the message.

Example: "VER0001E"

