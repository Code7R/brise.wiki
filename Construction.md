# Preparation

This project uses the signal pins of the uC board as power supply for the sake of convenience. Connecting power supply directly to GND/VCC might improve the signal quality (to be checked!).

Check the board and identify the pins which are can be used as power supply (means: are not used by any pre-connected hardware on the board) and which can server as IO input. Ideally, those pins should be in the same block and be ordered in the appropriate sequence which fits S/G/V pins of the TEMT6000 sensor with respect of their purpose.
For the sample configuration in this project, the uC board in use is a cheap "Pro Micro" where the chosen pins are in the far corner, starting from A10 pin.

Prior to soldering the sensor to the uC board, build and flash the firmware to the board and check the power supply. The voltage levels on the (for the sensor) designated GND and VCC pins shall be matching and the voltage should be stable.

# Construction

* Solder the small pin bar (usually delivered with the TEMT sensor) to the uC board with the insulator towards to the board.
* Find some spacer (heat-tolerant!) which covers the board with a few mm distance so that you can bring the TEMT sensor onto the pins within soldering distance, and solder it together