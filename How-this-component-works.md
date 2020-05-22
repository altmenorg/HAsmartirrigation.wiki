This section describes how this component works and how the input values you specify when setting up the component result in the values and attributes of the three entities created.

### Rationale
This component uses the industry-standard approach of calculating a Base Schedule Index (BSI) based on reference evapotranspiration values. It then compares these reference values to the actual current values and calculates the amount of time the irrigation needs to run to compensate for evapotranspiration. Information can be found at https://www.rainbird.com/professionals/irrigation-scheduling-use-et-save-water, amongst others.

### Definitions
The following definitions are used in this component:
- **Area**: total area that the irrigation system reaches in m<sup>2</sup> or sq ft
- **Adjusted Run Time** : time in seconds that the irrigation system needs to run to compensate for any net moisture lost.
- **Base Schedule Index (BSI)**: is the number of seconds the irrigation needs to run to compensate for the highest reference evapotranspiration value provided
- **Bucket**: Running total of net precipitation. Negative values mean that irrigation is required. Positive values mean that more moisture was added than has evaporated yet, so irrigation is not required. Should be reset to `0` after each irrigation, using the `smart_irrigation.reset_bucket` service.
- **Evapotranspiration**: the moisture evaporating from the soil and plants due to factors such as wind speed, sun exposure and temperature
- **Flow**: the amount of water that runs through a single sprinkler in liters or gallons per minute
- **Peak Evapotranspiration**: the highest evapotranspiration value in the reference evapotranspiration values.
- **Precipitation**: sum of rain and snow fall in mm or inch
- **Precipitation Rate**: the output of the irrigation system across the whole area in mm / hour or inch / hour
- **Netto precipitation**: the net evapotranspiration in mm or inch, negative values mean more moisture is lost than gets added bu rain/snow, while positive values mean more value is added by rain/snow than evaporates.
- **Reference evapotranspiration**: the reference evapotranspiration values provided by the user - one for each month.
- **Throughput**: the output of the irrigation system in liters or gallons per minute
- **Water budget**: percentage of current evapotranspiration vs peak evapotranspiration


### Calculating Base Schedule Index
The Base Schedule Index (BSI) is the number of seconds the irrigation needs to run to compensate for the highest reference evapotranspiration value provided. This is a static value based on the user input, calculated once at setup.
It is defined as:
![](https://raw.githubusercontent.com/jeroenterheerdt/HAsmartirrigation/master/images/bsi.png)

### Calculating Adjusted Run Time
The Adjusted Run Time (ART) is the number of seconds the irrigation needs to run to compensate for moisture lost that is not compensated by rain or snow. It is defined as:
![](https://raw.githubusercontent.com/jeroenterheerdt/HAsmartirrigation/master/images/art.png)

Evapotranspiration is calculated using the Penman - Monteith method. More details are in [Allen RG, Pereira LS, Raes D, Smith M (1998) Crop evapotranspiration](http://www.fao.org/3/X0490E/x0490e00.htm). This component uses the [PyETo module to calculate the fao56 evapotranspiration value](https://pyeto.readthedocs.io/en/latest/fao56_penman_monteith.html).