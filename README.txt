# DualSense-Car-Control
Controlling two motors using a DualSense Controller with Bluepad32

# Controller.ino
It is the esp32 code, the struct called GamepadData is the data that gets sent to the stm32 via uart6.
To increase the amount of data or buttons, simply add another variable inside.
However, you will have to update checksum as well.
