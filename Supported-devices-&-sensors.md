list of all sensors and their properties. ( f: set by fritzbox, d: set by device )
* alarm sensor v0
  * d: arlam state
* temperature sensor v0
  * measured temperature ( 0.1° - 0.5° steps )
  * f: offset
* switch/socket v0
  * on/off
  * f: switch mode ( schedule/manuel )
  * f: device locked
  * f: device api locked
* energymeter v1
  * measured power
  * measured voltage
  * metered power
  * measured current ( >= v1 )( calculated )
* thermostat v0
  * on/off
  * measured temperature ( 0.5° steps )
  * target temperature ( 0.5° steps )
  * f: comfort temperature
  * f: night temperature
  * f: device api locked
  * f: device locked
  * d: battery state ( 0 - 100% )
  * d: battery low warning
  * d: open window
  * d: device error
* fritzbox v1
  * f: os version
  * f: alarm update available 