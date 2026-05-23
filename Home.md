
# Solar-Thermal System







## Resources

0. Chemists at Polymer Composite Inc were incredibly helpful
1. Amazon for ordering most components
2. Local hardware store for some plumbing fittings, supplies, and tools
3. ChatGPT to help me debug problems, explain APIs, write code.  This makes embedded development much more efficient and fun, but it isn't perfect, so beware of it giving super detailed advice that seems amazing .. but can lead to some wasted hours.
4. Arduino support to report problems with the Arduino IDE on my M3 Mac mini (they were super helpful)

## Pin assignments (project documentation probably not of interest to others)

Grey CAT5:

* Call for heat +12V/Ground from spa is in blue CAT5 and the blue and blue/white pair
* Spa heat enable +12V/Ground to spa is in blue CAT5 and the orange and orange/white pair
* There are two spare wire pairs

Blue CAT5:
* +5VDC/ground for LM35 from controller is in the grey CAT5 and the brown and brown/white pair
* Spa LM35 signal to the controller is in the grey CAT5 and the orange/white wire
* Spa valve motor wires blue/yellow wires connects to the grey CAT5 and the blue and blue/white pair
* Spa valve position status common wire is black and connects to the grey CAT5 green/white wire
* Spa valve position "open" status wire is green and connects to the grey CAT5 green wire
* Spa valve position "closed" status wire is red and connects to the grey CAT5 orange wire


## Tank Refinishing

![Tank without heat exchangers, before epoxy](https://github.com/user-attachments/assets/b7a09a4e-818c-41c3-a533-83fbdbb54efa)

![Tank after refinishing, before insulation](https://github.com/user-attachments/assets/3649a3bb-68cb-46c1-bffb-9e1ace458295)

This shows the Takagi water heater, the vertical pipes taking the thermal mass water to and from the roof panels, and the domestic hot water heat exchanger partially connected.  The three ball valves to the left of the Takagi are in "bypass" mode, so that my home had hot water during this project.  Underneath the Takagi is a mixing valve that can optionally mix cold water in case the thermal mass is so hot that it would other present a scalding risk.

![Tank with water lines to roof panels connected](https://github.com/user-attachments/assets/36a97e13-1cae-4a5d-9ef2-2f8a84a44f10)

This shows an 18B20 tank temperature sensor (grey patch in the middle of the frame with a wire leading from it), which is part of a sensor network in my home that is not connected to the solar-thermal controller.  Also shown is the domestic hot water input and output to its heat exchanger, the tank fill plumbing that takes water from the input to the heat exchanger, a sight gauge made from 1/2" vinyl tubing, an overflow drain line (1/2" PEX-A), and the solar pump (a red Grundfos multi-speed pump), and a pressure-relief valve.  The pressure-relief valve is only needed if both the heat exchanger ball valves are closed and the tank heats up -- which would be "operator error". However, with this valve, I do not need to worry about someone closing both of these valves at the same time, with water in the lines, etc.  The Grundfos pump, the solar pump, has been in operation for 15 years, as had the corroded copper plumbing leading up to it.  But it works fine.

![Plumbing side of tank](https://github.com/user-attachments/assets/b962f394-b009-48aa-8581-064c36f0c8fd)





