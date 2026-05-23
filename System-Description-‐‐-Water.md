## System Description

At the center of the system is an insulated water tank, which serves as a thermal mass, with two heat exchangers.  The tank measures four feet on a side and holds about 4,000 pounds of water. A water pump, called the "solar pump", pushes water up to copper solar panels that are mounted on a south-facing roof.  There are temperature sensors in one of the panels, on the side of the tank, and in the spa.  When the code senses that the panels are warm enough, it turns on the solar pump, which causes the thermal mass to warm.

The two heat exchangers are immersed in this thermal mass water.  One heat exchanger is made from 1" copper tubing and carries domestic water that is heated by passing through this heat exchanger.  The heated water then passes through a Takagi natural-gas fired flash heater before it is distributed for use in our home.  If the thermal mass is warm enough that it alone can heat the domestic hot water sufficiently, the controller turns off the Takagi.  Otherwise, the Takagi provides whatever increase in heating is needed. By heating the water before it passes through the Takagi, the Takagi will consume less natural gas.  I expect that from mid March through mid October, the Takagi will be off 99% of the time.

The other heat exchanger that is immersed in the solar mass water is made from 1/2" stainless steel tubing and carries water from our spa.  A valve I added to the spa allows spa water to travel through this heat exchanger.  When the code detects that the spa is warm enough that it can be heated solely with the thermal mass, it disables the spa's own electric heater.  When the code senses that the spa is trying to turn on its own heater, i.e., that is is "calling for heat", the controller opens the valve, which allows the spa water to pass through the heat exchanger (and return to the spa several degrees warmer).

The system also controls a recirculation pump that pushes water through my homes hot water supply pipes during the day and early evening.  This is a convenience as it means that hot water will be available more readily when needed.  It also saves water because little water needs to run before the hot water taps supply sufficiently warm water for use.  If the solar mass is warm enough that the controller has turned off the Takagi, the controller runs the recirculation pump at night as well.

This diagram shows the thermal mass, the pump that pushes the water that comprises the thermal mass up to the panels, the panels themselves, and the return line that brings the heated water back to the thermal mass.  The blue dots show the location of temperature sensors.  Not shown are the heat exchangers, spa, etc.

<img width="699" height="706" alt="image" src="https://github.com/user-attachments/assets/971d95f4-f9a2-479f-83dc-2b1fff49a545" />

This diagram shows the same thermal mass as above, but with the two heat exchangers, one for warming spa water and the other for heating domestic hot water.  In addition, it shows the recirculation pump that moves water through the hot water pipes to make hot water available quickly, and the Takagi natural-gas fired flash heater.  [Both diagrams used images generated with ChatGPT and subsequently edited with Apple Pages.]

![Thermal Mass with Heat Exchangers, recirculation pumps, and Takagi](https://github.com/user-attachments/assets/a92d53cd-6f23-4759-a6f4-394bb041586d)

## Spa Pictures

This image shows:

1. The spa's recirculation pump (to the right of the blue US Solid valve)
2. The PVC T fitting added to the spa's vinyl tubing, reinforced with 1/2" PVC pipe zip-tied to the tubing
3. Foam tape wrapped around the fitting and the tubing, to keep the LM35 temperature sensor as close to spa water temperature as possible
4. The US Solid motorized valve that allows some of the water from the output of the recirculation pump to travel through the heat exchanger in the thermal mass.
5. The two CAT5 cables that go between the spa and the solar-thermal controller.
    a. The blue CAT5 terminates inside of the spa controller's box and carries the "calling for heat" signal from spa to solar-thermal controller and the "electric heater enable" signal from the solar-thermal controller to the spa
    b. The grey CAT5 terminates in the upper left side of the frame and has three wires for the LM35 (ground, +5VDC, and signal) and five for the US Solid valve (two for the valve motor, three for the position sensing)
![Spa plumbing and electronics (front cover removed)](https://github.com/user-attachments/assets/1718bbb4-8a27-4b5e-90d1-048f64ce9321)

This picture shows the tiny relay board that is powered by the solar-thermal controller (not the spa) and controls 12VDC power to the high-current relay in the upper left that feeds the electric heater.  When this relay is unpowered, the flow of current to the coils of this heater relay is interrupted and the spa's electric heater will not come on.  A pair of wires (the orange and orange/white pair in the  blue CAT5) from the solar-thermal controller drive this tiny relay board.  Another pair of wires (the blue and blue/white pair in the same blue CAT5) send to the solar-thermal controller 12VDC when the spa is calling for heat and 0V when it is not.  This pair terminates at the input of an onto-isolator in the solar-thermal controller.  The output of this onto-isolator goes to a digital input pin of the Arduino which is configured with a pull-up.  When the spa is calling for heat, this pin reads 0 (or "LOW" in the code, when it is not, it reads non-zero ("HIGH" in the code).

![Modified Spa Controller](https://github.com/user-attachments/assets/4e254e2f-1a94-48de-bf05-52f43dc06018)

Here is the same modification, but tucked a plastic pouch and placed in the upper right where there is space and not components that are likely to get too hot.

![Spa controller with modifications](https://github.com/user-attachments/assets/34078d71-75d8-4df6-85c7-5ba69fbcc931)

There is black plastic cover that protects the spa's controller and of course that is in place normally.  Caution to those who might want to modify their spa controllers in a similar way: be sure to shut off power to the spa before modifying it and, of course, you'll be voiding your warranty for the spa, or at least with any problems you might have with the controller.  I did not consult Hot Springs nor did I get any documentation to help me in this modification.  I just traced wires, read the ECB silkscreened labels, and measured voltages.
