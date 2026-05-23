## Reflections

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
