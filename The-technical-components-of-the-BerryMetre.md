# Working principle of the BerryMetre
The BerryMetre Core is an Arduino Pro Mini 5V that uses its digital pins to periodically activate and deactivate PN2222A transistors and their connected load resistors in order to simulate a realistic load for the connected solar cell, whose voltage is then measured at one of the analogue pins. This obviously only works within the limitations of the Arduino, i.e., for solar cells with a maximum voltage of 5V delivering a maximum of 40mA, but this is perfectly fine for the Berry Solar Cells produced during the workshop. While this working principle is slightly different from commercially available solar simulators, that measure a solar cell in discrete voltage steps between the open-circuit voltage Voc and the short-circuit current Isc, using only transistors and resistors keeps the cost of the device low. In essence, the minimum components for the BerryMetre Core are:
* A 5V microcontroller
* 12 PN2222A transistors
* 12 base resistors (e.g., 330 Ohm or 680 Ohm)
* 12 load resistors, common values between around 100 Ohm and around 100 kOhm

The majority of resistors spread between 100-1000 Ohm and 1-10 kOhm. Those components also make it easy to build a "breadboard" version of the BerryMetre Core using a standard Arduino Uno or Arduino Mega if you want to add more transistors and load resistors. The scan sequence to measure a solar cell has been implemented that all load resistors are off by default and the solar cell therefore is close to its Voc. For every step of the load sequence:
1. The transistor is switched to activate the load resistor
2. Wait for a defined time to account for dwelling/responsoe of the solar cell
3. Measure the resulting voltage at the analogue pin
4. Deactivate the transistor and load resistor
5. Wait again for a defined time to account for dwelling/response of the solar cell

Using this sequence for every transistor/load resistor, the resistors are activated/deactivated from lowest resistance to highest resistance, taking the response time of the solar cell into account, which can have a significant effect on the results. The dwell time currently is the only parameter that can be configured externally, since it is the most important factor determining the responsiveness of the measurements. Higher dwell times give better measurements, but results in much slower measurements. 50ms is set as the default for the dwell time, but values as low as 25ms can still provide acceptable results while giving a good framerate for the visualisation of the data.

# Communicating with the outside world
While the Arduino Pro Mini 5V has been chosen due to its voltage being able to reliably switch the load transistors, a Wemos D1 Mini has been selected as a relay between the BerryMetre Core and the outside world. On one side, the Wemos D1 Mini is connected to the Arduino Pro Mini 5V via the Tx/Rx pins to communicate via serial, and on the other side UDP packages are sent via regular WiFi. Both protocols are relatively easy to implement and have the advantage that they are "human-readable" and therefore can be debugged easily. The fire and forget nature of UDP also makes it easy for the Wemos, since it does not need to take care of any connections or timeouts.

# Real-time visualisation of the J-V-curve
The main output during the experiment is the J-V-curve, which also determines the current power output of the solar cell, and is used to calculate the maximum power point (MPP) of the solar cell. The BerryMetrePythonReceiver is probably the most complex part of the setup. As its primary function, it does:
* Receive UDP packages from the BerryMetre
* Process the received package and calculate current and power
* Visualise processed data in real-time using Matplotlib

The secondary functions of the script are triggered through a keyboard shortcut or a dedicated **big red button**:
* Save a screenshot of the current measurement
* Upload the measurement to the configured cloud storage
* Tweet the measurement results using the configured Twitter account
* Create a QR code and sticker of the measurement
* Print the sticker

To keep the visualisation responsive, multithreading has been implemented using the following principles:
* The main thread visualises the data with Matplotlib using background caching and blitting, and triggers the secondary functions in a separate thread
* A UDP thread processes incoming UDP packages
* Keyboard inputs can trigger secondary functions in a separate thread
