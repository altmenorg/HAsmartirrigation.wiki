If you wanted to expose more of the calculations to get history diagrams of relevant parts, this configuration can help: it uses the sensor templating to expose both the bucket and netto precipitation as individual sensors:
```
sensor:
- platform: template
  sensors:
    smart_irrigation_hourly_netto_precipitation:
      friendly_name: Smart Irrigation Netto Precipitation (updated hourly)
      value_template: "{{state_attr('sensor.smart_irrigation_hourly_adjusted_run_time','netto_precipitation')|float}}"
      icon_template: "mdi:sprinkler-variant"
      unit_of_measurement: mm # or inch if you're so inclined
    smart_irrigation_bucket:
      friendly_name: Smart Irrigation Bucket
      value_template: "{{state_attr('sensor.smart_irrigation_daily_adjusted_run_time','bucket')|float}}"
      icon_template: "mdi:sprinkler-variant"
      unit_of_measurement: mm # or inch if you're so inclined
```