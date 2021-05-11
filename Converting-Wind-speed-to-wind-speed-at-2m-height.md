This component requires wind speed to be measured at 2 meters (6' 6 3/4") height. If using the Open Weather map mode the component automatically takes care of this (as per https://github.com/jeroenterheerdt/HAsmartirrigation/issues/57 their API provides the measurement at 10 meters above ground), but it is important to note when you use your own sensors (for example from your own weatherstation or another service). While it is common to take measurement at 2 meters above ground, this is not always the case.
If you measurement is not 2 meters above ground you must convert it before passing it into this component by using this formula:

![](https://github.com/jeroenterheerdt/HAsmartirrigation/blob/master/images/ws2m.PNG?raw=true)

Note that the wind speed measurement is expected to be either in km/h (if using the metric system) or in miles/h (if using the imperial system), but the height parameter (H) has to be specified in **meters**.

In Home Assistant you can leverage the following template sensor:
```yaml
sensor:
  - platform: template
    sensors:
      wind_at_2m:
        friendly_name: Wind Speed at 2m
        value_template: "{{states('[name of your wind speed sensor (WSmeasured)]')|float()*(4.87/log((67.8*[height the wind speed was measured on in meters (H)])-5.42))}}"
```