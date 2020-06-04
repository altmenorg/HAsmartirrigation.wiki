This page provides insight into how this component should behave in certain weather conditions. With this you should be able to do a sanity check against your configuration and make sure everything is working correctly.

The scenario is as follows - we will look at several days, the precipitation and evapotranspiration for those days, the effects on the various calculations that this component makes and whether or not irrigation should be triggered. Note the values for precipitation and evapotranspiration are made up and are not representative of any real-life situation.

Initially, the `bucket=0`, so the `daily adjusted run time (ART)=0` as well.

|Day|Weather type|Precipitation|Evapotranspiration|Netto Precipitation (=precipitation - evapotranspiration)|Bucket during the day|Daily Adjusted Run Time during the day|Bucket after update (11 PM by default)|Daily Adjusted Run Time after update (11 PM by default)Irrigation required|
|---|---|---|---|---|---|---|---|---|---|
|1|Partly cloudy|0.50|0.10|0.40|0|0|0.40|0|No|