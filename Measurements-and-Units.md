The component can operate in three modes:
1) Full Open Weather Map. In this mode all data comes from Open Weather Map and you do not need any another configuration for sensors.
2) Full Sensors. In this mode all data comes from sensors that you provide and Open Weather Map is not used.
3) Mixed. A combination of 1) and 2). In this mode part of the data comes from Open Weather Map and part from sensors you provide.

When in mode 2) (Full Sensors) or 3) (Mixed) the following measurements and units are expected. Keep in mind that the component will expect units to match your Home Assistant configuration (imperial vs metric system).

- Precipitation (rain/snow) in mm or inch.
- Temperature in degrees C or F.
- Maximum temperature in degrees C or F. If you do not have this information, you can use the [Daily Sensor (custom component by the same author)](https://github.com/jeroenterheerdt/HADailySensor) to provide this.
- Minimum temperature in degrees C or F. If you do not have this information, you can use the [Daily Sensor (custom component by the same author)](https://github.com/jeroenterheerdt/HADailySensor) to provide this.
- Dewpoint in degrees C or F.
- Humidity in %.
- Pressure in mbar, hPa or psi.
- Wind speed in km/h or mile/h.

