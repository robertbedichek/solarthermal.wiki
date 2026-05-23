
# Solar-Thermal System







## Schematic Diagrams

The controller board:

<img width="1245" alt="image" src="https://github.com/user-attachments/assets/ff9a198d-407a-4668-8982-58b22b84a0e6" />


The 4-relay board, two of which I used for this controller:

<img width="1018" alt="image" src="https://github.com/user-attachments/assets/cdcddd2d-9091-441a-8b22-53b7c81f620b" />

I could find no schematic for the Sparkfun LCD, but here is a link to the Sparkfun web page that describes it:

[SerLCD](https://www.sparkfun.com/sparkfun-20x4-serlcd-rgb-backlight-qwiic.html)

This is the documentation for the real time clock I used for this controller:

[Adafruit RTC](https://cdn-learn.adafruit.com/downloads/pdf/adafruit-ds3231-precision-rtc-breakout.pdf)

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

## Problems

The Sparkfun 4-relay board proved to have an unreliable 5VDC power supply.  I went through several of these before giving up and installing an external 12V-to-5VDC buck converter to generate reliable 5VDC for this relay board and other things. I do not believe I was abusing the relay board's power supply or anything else about it.  

The Sparkfun 4-SSR board, now discontinued, was also unreliable.  I wound up just using it for its SSRs and its ability to hold them mechanically.  The controller powers the SSR low voltage control inputs directly from discrete Arduino outputs.

The first US Solid valve I got over-rotated when closing, with the result being slightly open when it was supposed to be closed.  I was unable to adjust the stop-points and the vendor sent me a replacement valve, which is working well so far.

When I added the last I2C device, the RTC, I2C devices that had been working at 400 kbps, would only work at 100 kbps.  I found that all the pull-ups together brought the pull-up resistance on the SDA and SCL lines to about 1.2 kilo-ohms, which was too low for the I2C drivers in all the devices.  I used diagonal cutters to cut out the 4.7 k-ohm resistors on the SerLCD device and that cured the problem.

The first time I glued a PVC T fitting into the 1" vinyl tube that carries water from the spa recirculating pump to the spa's electric heater, it leaked.  When I redid it, I used a different cement, I zip-tied a 1/2" PVC pipe to both sides of the fitting to reduce flexing loads on the new fitting, I let it cure for a day, and I added a second sealant for good measure.  

I tried various methods to clean the tank.  I wish that I had gotten a good mask to avoid inhaling particulates from the start.  I used angle grinders with grinding disks, but better was using a wire brush head on the angle grinder.  I tried sand blasting, but that was ineffective.  If I had had a commercial high volume sand blaster, it probably would have worked well, but that was far beyond what I had access to.  The grinding and polishing of the old tank took a long time and was difficult work.

If I had to do it again, I would not have tried to weld in replacement sections.  In the end, the epoxy worked well and there were far too many leaks to fix via welding.  And even if I could have welded all the leaks shut, the tank still needed a coat of epoxy to stop future leaks as the metal had been permanently damaged from over heating when the tank was built.

The first epoxy I used was HTE (high temperature epoxy), but this was not a good choice.  Any of the epoxies would be able to take the 170F maximum water temperature.  I applied a number of coats of epoxy with sanding, polishing, and cleaning between coats.

I ordered LM35 temperature sensors from Bridgold and they were counterfeit.  I should have checked their customer happiness, half of their customers reported the same thing.

The OS upgrade of my Arudino host, an Intel-based Mac mini, bricked it.  I spent a lot of time trying to recover it.  I switched to buying a new M3 Mac mini and it took a long time to get the Arduino tools to run correctly on it.  The key step was that I needed to have Rosetta-2 installed and that is no longer installed by default.  ChatGPT had me trying a lot of exotic and tricky fixes that didn't work and never mentioned Rosetta-2.  However, when I filed a bug with Arduino, their auto-reply message suggested this and it fixed the problem immediately.

My initial placement of the return water from the heat exchanger was in the filter box.  However, that meant that the valve would cycle frequently because the hot water quickly got through the filter, to the recirculation pump, and to the spa's temperature sensor.  Cycling frequently could reduce the lifespan of the valve and it means that one hears the valve cycle frequently while enjoying a soak.  I am experimenting with having the return water come out at the bottom of the spa. The spa's own heater returns water at the bottom of the spa.

## Tank Refinishing

![Tank without heat exchangers, before epoxy](https://github.com/user-attachments/assets/b7a09a4e-818c-41c3-a533-83fbdbb54efa)

![Tank after refinishing, before insulation](https://github.com/user-attachments/assets/3649a3bb-68cb-46c1-bffb-9e1ace458295)

This shows the Takagi water heater, the vertical pipes taking the thermal mass water to and from the roof panels, and the domestic hot water heat exchanger partially connected.  The three ball valves to the left of the Takagi are in "bypass" mode, so that my home had hot water during this project.  Underneath the Takagi is a mixing valve that can optionally mix cold water in case the thermal mass is so hot that it would other present a scalding risk.

![Tank with water lines to roof panels connected](https://github.com/user-attachments/assets/36a97e13-1cae-4a5d-9ef2-2f8a84a44f10)

This shows an 18B20 tank temperature sensor (grey patch in the middle of the frame with a wire leading from it), which is part of a sensor network in my home that is not connected to the solar-thermal controller.  Also shown is the domestic hot water input and output to its heat exchanger, the tank fill plumbing that takes water from the input to the heat exchanger, a sight gauge made from 1/2" vinyl tubing, an overflow drain line (1/2" PEX-A), and the solar pump (a red Grundfos multi-speed pump), and a pressure-relief valve.  The pressure-relief valve is only needed if both the heat exchanger ball valves are closed and the tank heats up -- which would be "operator error". However, with this valve, I do not need to worry about someone closing both of these valves at the same time, with water in the lines, etc.  The Grundfos pump, the solar pump, has been in operation for 15 years, as had the corroded copper plumbing leading up to it.  But it works fine.

![Plumbing side of tank](https://github.com/user-attachments/assets/b962f394-b009-48aa-8581-064c36f0c8fd)





