The diagnostic / storage file is in a JSON format and lists your configuration settings, your zones, sensor groups and modules.
It also lists the weather data collected. The weather data is stored in the metric system, so might not match up with what you see in the UI.
Here's a list of units:

- Dewpoint, Temperature: degrees Celsius (C)
- Evapotranspiration, Total Precipitation: millimeters (mm)
- Humidity: Percentage (%)
- Pressure: converted to absolute if provided as relative pressure and stored in hPa
- Solar radiation: megajoule per day per square meter (MJ/day/m2)
- Windspeed: meter per second (m/s)

The reason we're using these units is consistency but also because the most-used module (PyETO) requires the data to be provided in these units (at least, that's what the limited documentation and code seem to imply).
For those interested, here's the function that does this most of the conversion in code (with the except of the absolute to relative conversion for pressure): https://github.com/jeroenterheerdt/HAsmartirrigation/blob/7c206809ac35a686a16eb8b3b209d030a28463f7/custom_components/smart_irrigation/helpers.py#L115