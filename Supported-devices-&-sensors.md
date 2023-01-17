list of all sensors and their properties. ( f: set by fritzbox, d: set by device )
* alarm sensor
  * d: arlam state
* temperature sensor
  * measured temperature ( 0.1° - 0.5° steps )
  * f: offset
* switch/socket
  * on/off
  * f: switch mode ( schedule/manuel )
  * f: device locked
  * f: device api locked
* energymeter
  * measured power
  * measured voltage
  * metered power
  * measured current ( calculated )
* thermostat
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
* fritzbox
  * f: os version
  * f: alarm update available 