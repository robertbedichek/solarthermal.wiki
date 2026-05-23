## Telemetry

The controller emits lines of text through a USB serial connection to a Mac mini.  Here are a few sample lines with a header that is emitted periodically.


***


```# Apr 1 14:53:24 2025 solarthermal 0 780 0 1628 built: Apr  1 2025 14:26:05
# Date     Time     Tank LPan RPan Aveg SpaT SpaH Spmp Rpmp Taka Call Open Clsd Time Erro
2025-04-01 14:53:55  114  133  119  126  103    0    0    0    1    0    0    1    0    0
2025-04-01 14:54:16  114  134  122  128  103    0    1    0    1    0    0    1    0    0
2025-04-01 14:54:39  114  136  125  131  103    0    1    0    1    0    0    1    0    0
2025-04-01 14:55:07  114  140  127  134  103    0    1    0    1    0    0    1    0    0

```
***
This shows the date and time followed by the temperatures (in Fahrenheit) of the tank, two of the panels, and the spa.  There there are nine booleans: whether the spa's electric heater is enabled, whether the solar pump is on, whether the recirculation pump for domestic hot water is on, whether the Takagi is powered, whether the spa is calling for heat, whether the spa valve is open or closed, whether there's been a valve operation that timed out, and whether there is been some error in the way the valve API was called.

This data is captured by the Python script "gobble_solarthermal.py" that runs on the Mac mini host (when I'm not connected via the Arduino IDE).  This script absorbs the emitted lines and sends them via ssh to bedichek.org, where they are appended to a file 'solarthermal.txt', which is included by Javascript.

[Telemetry from my home](https://bedichek.org/home)
