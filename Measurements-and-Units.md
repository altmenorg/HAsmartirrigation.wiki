The component can operate in three modes:
1) Full Open Weather Map. In this mode all data comes from Open Weather Map and you do not need any another configuration for sensors.
2) Full Sensors. In this mode all data comes from sensors that you provide and Open Weather Map is not used.
3) Mixed. A combination of 1) and 2). In this mode part of the data comes from Open Weather Map and part from sensors you provide.
4) Not calculating. In this mode a sensor is used to provide the evapotranspiration value and the component does not do any calculations. In this mode, you will also need to provide a sensor for precipitation.

When in mode 2) (Full Sensors), 3) (Mixed) or 4) (Not calculating) the following measurements and units are expected. Keep in mind that the component will expect units to match your Home Assistant configuration (imperial vs metric system).

- Precipitation (rain/snow) in mm or inch. When using a sensor, note that this needs to be a cumulative daily sensor.
- Temperature in degrees C or F.
- Maximum temperature in degrees C or F. If you do not have this information, you can use the [Daily Sensor (custom component by the same author)](https://github.com/jeroenterheerdt/HADailySensor) to provide this.
- Minimum temperature in degrees C or F. If you do not have this information, you can use the [Daily Sensor (custom component by the same author)](https://github.com/jeroenterheerdt/HADailySensor) to provide this.
- Dewpoint in degrees C or F.
- Humidity in %.
- Pressure in mbar, hPa or psi.
- Wind speed in km/h or mile/h, measured at 2 meters above ground (approx. 6' 6 3/4"). If your measurement is not at 2 meters above ground, convert it using [this formula](https://github.com/jeroenterheerdt/HAsmartirrigation/wiki/Converting-Wind-speed-to-wind-speed-at-2m-height). 
- Solar radiation in W/m2 or W/sq ft
- Evapotranspiration in mm or inch. Note that this needs to be a cumulative daily sensor.

