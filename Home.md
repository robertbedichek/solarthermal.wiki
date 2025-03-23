
# Solar-Thermal System

This project is composed of code, control logic that run the code, pumps, and plumbing.  The purpose is to use sunlight to heat water for human benefit.  At the center of the system is an insulated water tank, which serves as a thermal mass, with two heat exchangers.  The tank measures four feet on a side and holds about 4,000 pounds of water. A water pump, called the "solar pump" in the code, pushes water up to copper solar panels that are mounted on a south-facing roof.  There are temperature sensors in one of the panels, on the side of the tank, and in the spa.  When the code senses that the panels are warm enough, it turns on the solar pump, which causes the thermal mass to warm.

The two heat exchangers are immersed in this thermal mass water.  One heat exchanger is made from 1" copper tubing and carries domestic water that is heated by passing through this heat exchanger.  The heated water then passes through a Takagi natural-gas fired flash heater before it is distributed for use.  If the thermal mass is warm enough that it alone can heat the domestic hot water sufficiently, it turns off the Takagi.  Otherwise, the Takagi provides whatever increase in heating is needed. By heating the water before it passes through the Takagi, the Takagi will consume less natural gas.

The other heat exchanger that is immersed in the solar mass water is made from 1/2" stainless steel tubing and carries water from a nearby spa.  A valve added to the spa allows spa water to travel through the heat exchanger.  When the code detects that the spa is warm enough that it can be heated solely with the thermal mass, it disables the spa's own electric heater.  When the code senses that the spa is trying to turn on its own heater, i.e., that is is "calling for heat", it opens the valve, which allows the spa water to pass through the heat exchanger and thus return to the spa several degrees warmer.

The system also controls a recirculation pump that pushes water through the hot water pipes during the day and early evening.  This is a convenience as it means that hot water will be available more readily when needed.  It also saves water because little water needs to run before the hot water taps supply sufficiently warm water for use.


