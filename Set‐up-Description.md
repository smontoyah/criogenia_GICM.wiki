## System

The liquid nitrogen immersion system consists of a linear motion mechanism coupled with a NEMA17 stepper motor. This motor is controlled by an ATmega328 microcontroller through a 8825 driver.

The test platform is located at the bottom of the "arm." It houses two PT100 resistance temperature sensors, specially designed for cryogenic temperatures (down to -200°C), and a general-purpose connector where the electronic components to be characterized are connected. From this connector, a series of cables extend to the measurement instruments.

### Temperature Measurement

The temperature measurement system includes the previously described sensors and their corresponding MAX31865 resistance-to-temperature conversion modules. The data acquisition system relies on an ATmega32U microcontroller, which reads data from the modules using the SPI protocol. The microcontroller then transmits the data to a desktop computer via serial communication. On the computer, a Python backend receives the data and presents it through a GUI designed in PyQt.

### Current and Voltage Measurement

For the electrical characterization of electronic components, IV (current vs. voltage) curves are typically obtained. To achieve this, a Keithley 236 source measure unit and an HP 3456A voltmeter are used, both interfaced with a desktop computer via GPIB USB. A Python script, responsible for managing GPIB communication, sends the necessary control commands to perform the required voltage or current sweeps and handles data acquisition. The data is then presented in a GUI where the IV curves are plotted alongside temperature graphs.

### Cryogenic System

The cryogenic system includes a cylindrical liquid nitrogen reservoir connected to a vacuum pump to reduce thermal conductivity between the inner and outer walls. In its initial version, the reservoir needs to be refilled each time it is used.
