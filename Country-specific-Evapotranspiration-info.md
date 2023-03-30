As an alternative or replacement for the World Water & Climate Institute Atlas, please use the following country-specific sources. Please reach out to add your country!
### Australia
The Australian Bureau of Meteorology average and monthly evapotranspiration data grid provides evapotranspiration data: http://www.bom.gov.au/jsp/ncc/climate_averages/evapotranspiration/index.jsp?maptype=1&period=an#maps.
Potential options from this tool include 'Areal Actual', 'Areal Potential', and 'Point Potential' and I haven't read up enough to know what the best would be to recommend for use here. Based on the small synopsis on the page it seems like 'Areal Actual' would be the most appropriate.
It's also worth noting that this generates month data-sets that are space delimited where each cell represents 0.1 degree 'cells' starting from a known corner (specified at the top of the file). Refer to https://github.com/jeroenterheerdt/HAsmartirrigation/issues/79 for more information.

### France
https://donneespubliques.meteofrance.fr/?fond=produit&id_produit=117&id_rubrique=39

### Germany
The data can be found here in 1/10mm: https://opendata.dwd.de/climate_environment/CDC/derived_germany/soil/multi_annual/mean_91-10/derived_germany_soil_multi_annual_mean_91-10_VGLS.txt (real evapotranspiration over grass and loamy sand). Before entering this data, the data has to be divided by 10 to have the mm values.

### Israel
https://ims.gov.il/en/evaporation

### Latvia
Here's a paper that lists ET data for Latvia: https://www.geo.lu.lv/fileadmin/user_upload/LU.LV/Apaksvietnes/Fakultates/www.gzzf.lu.lv/Folia_Geographica/FG_raksti_2004/2004Geografiskie_raksti_XII_2.pdf, although it's on the monthly level, so you will need to divide it by 30.

### New Zealand
Data can be found at the National Institute of Water and Atmospheric Research (NIWA), National Climate Database. https://cliflo.niwa.co.nz/
Register for an account first https://cliflo.niwa.co.nz/pls/niwp/wh.do_help?id=sub_join
Use the Database Query form https://cliflo.niwa.co.nz/pls/niwp/wgenf.genform1
Select "Statistics Calculated from Observations", "Monthly Statistics", "Evaporation and PET". Then "Penman" potential evapo-transpiration. Then Add.
Next choose a station which is closest to your location has lots of sensors (Rain, Wind, Sun, Temp), then start/end dates.
Download the data.
This provides the total for the month and I believe Smart Irrigation requires the daily average for the month. So next divide the monthly values by the number of days in each month.

### Portugal

[https://api.ipma.pt/open-data/observation/climate/evapotranspiration/](https://api.ipma.pt/open-data/observation/climate/evapotranspiration/)