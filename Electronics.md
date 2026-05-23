
## Electronics -- The Controller

The core of the controller is a Sparkfun Arduino Redboard with Qwiic connectors for convenient connection to Qwiic peripherals.  The first four analog inputs of the Arduino measure voltages from LM36 temperature sensors (tank, spa, leftmost panel, and rightmost panel).  Digital inputs sense the four keys used for maintenance operations, whether the spa is calling for heat, and the position of the motorized valve added to the spa.  Digital outputs control three SSRs (solid state relays) those in turn control 120VAC power to the solar pump, the recirculation pump, and the Takagi water heater.

Via the I2C interface, using the Qwiic connector system, the controller talks to an LCD text display (4x20 characters) and a relay board.  Also through I2C, but plugged directly into the Arduino, is an Adafruit DS3231 Real Time Clock.  The relay board has four relays, three of which are used in this design.  Relays two and three control the 12VDC power to the valve motor (a US Solid 1/2" stainless steel motorized ball valve).  Relay four, when energized, enables another 12VDC relay I added to the spa's controller that allows the spa to power its electric heater.  It does this by gating the 12VDC from the spa's controller to the spa's heavy-current relay that controls the 240VAC power to the spa's electric heater.  Thus, the changes to the spa were only in the low voltage section and the only modification to the spa's controller was to snip the low-voltage and low-current wire leading to the 12VDC coil of the spa's heater relay.

## Solar-Thermal Controller Pictures

This image shows the solar-thermal controller.  The display indicates:

1. The time of day
2. The valve is 5 seconds into a manual open operation
3. The mode is diagnostic-heat-exchanger-valve
4. The tank is 118F, Panel 148F, and the spa is 104F
5. The recirculation pump is off (denoted by a minus sign)
6. The solar pump is on (denoted by a plus sign)
7. The spa's electric heater is not enabled
8. The spa is calling for heat

The red LED on the upper left is part of the opto-isolator for the "calling for heat" signal. I used an opto-isolator to ensure that the grounds of the controller and the spa were not shared and could be at different potentials.  The blue CAT5 on the left connects this controller to the modifications in the spa's controller (see image of the spa).  The black dongle on the right of the frame connects a pair of long-distance USB transceivers to allow me to debug and monitor this controller from a Mac mini in another part of my home more suited to housing sensitive electronics.

![](https://github.com/user-attachments/assets/570b2c90-aab1-4158-b577-85fc7940a3a2)


## Schematic Diagrams

The controller board:

<img width="1245" alt="image" src="https://github.com/user-attachments/assets/ff9a198d-407a-4668-8982-58b22b84a0e6" />


The 4-relay board, two of which I used for this controller:

<img width="1018" alt="image" src="https://github.com/user-attachments/assets/cdcddd2d-9091-441a-8b22-53b7c81f620b" />

I could find no schematic for the Sparkfun LCD, but here is a link to the Sparkfun web page that describes it:

[SerLCD](https://www.sparkfun.com/sparkfun-20x4-serlcd-rgb-backlight-qwiic.html)

This is the documentation for the real time clock I used for this controller:

[Adafruit RTC](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-ds3231-precision-rtc-breakout.pdf)
