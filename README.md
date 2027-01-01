# gfs-model-atmosphere-repo

NOAA's Global Forecast System at 0.25°, as gridded data for the
oceansensing.org ocean map: the 10 m wind, the 2 m and 850 hPa air
temperatures, sea-level pressure, the 500 hPa height, total cloud cover and
the precipitation rate, hourly from a day behind to two days ahead. And wind
gusts, the 2 m dew point, how warm it feels, visibility, the radar reflectivity
it forecasts, convective available potential energy and the depth of snow on the
ground, over the same hours. And the type of precipitation, the cover of low,
middle and high cloud, the precipitable water and the height of the freezing
level.

And how much rain and snow has fallen, and is forecast to fall, over the
United States and the area around it: from seven days back to seven days
ahead, and the snow of the season in the lower 48 states.

Updated hourly.

## Sources and credits

NOAA's Global Forecast System, from NOAA's open data on AWS, registry entry <https://registry.opendata.aws/noaa-gfs-bdp-pds/>. How warm it feels is worked out here from its temperature, dew point and wind, and the type of precipitation from its four yes-or-no fields and its rate; these are not NOAA products.

Rain that fell: NOAA Multi-Radar/Multi-Sensor System (MRMS), registry entry <https://registry.opendata.aws/noaa-mrms-pds/>, averaged here to 0.02°. Rain and snow forecast: NOAA National Weather Service, National Digital Forecast Database, registry entry <https://registry.opendata.aws/noaa-ndfd/>, the Weather Prediction Center from the fourth day on for rain, and NOAA's National Blend of Models, registry entry <https://registry.opendata.aws/noaa-nbm/>, from the fourth day on for snow and for Alaska, and around the United States; the six-hour amounts are added up here, and the totals are not an official National Weather Service product. Snow that fell: NOAA National Weather Service, National Gridded Snowfall Analysis. The totals of what fell in more than three days are added up here from the sources' daily amounts, and are not official NOAA products.

Water level ahead at coast stations: NOAA's Global Surge and Tide Operational Forecast System 2-D (STOFS-2D-Global), registry entry <https://registry.opendata.aws/noaa-gestofs/>. The stations are chosen and the hours thinned here. Coastal flood forecast: the highest water of each day at tide stations, worked out here from the same model, with the stations' datums and measured levels from NOAA's Center for Operational Oceanographic Products and Services (CO-OPS) and storm tracks from the National Hurricane Center. Neither is an official NOAA product, and neither is a warning.
