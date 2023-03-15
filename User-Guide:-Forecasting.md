OpenRemote includes a time series forecasting method for attributes, based on weighted exponential averaging, which is explained here.

Additional energy domain specific forecasting for power generation of solar panels and wind turbines are explained in the [Tutorial: Create your Energy Management System](https://github.com/openremote/openremote/wiki/Tutorial%3A-Create-your-Energy-Management-System).

# Time series forecasting

In many cases you have data with a repeating daily or weekly pattern. Examples are the temperature in a room (similar every day at the same time) or number of occupied office parking places (similar every weekday at the same time). For those types of time series data, you can apply  forecasting for attributes. 

To add this forecast and store it, you can add the two configuration items 'Has predicted data points' and 'Forecast'. For the 'Forecast' you will need to add five parameters in a JSON format:
- Type: the method applied: currently only weighted exponential averaging ("wea")
- Past period: the length of the period(s) in the past used for calculating the forecast ("P1D" for 24 hours or "P7D" for 7 days)
- Past count": the number past periods taken into account (can be an integer of 1 or higher, 1 means it takes the value of one past period back)
- Forecast period: the intervals at which the forecasted values are calculated ("PT1H" calculates a data point for every hour in the future)
- Forecast count: the number of data point calculated (can be an integer of 1 or higher, 24 means 24 hours if the Forecast period is 1)

An example to be filled in for the 'Forecast' configuration:
```JSON
{
  "type": "wea",
  "pastPeriod": "P7D",
  "pastCount": 4,
  "forecastPeriod": "PT1H",
  "forecastCount": 24
}
```

# See Also
- [Custom Deployment](https://github.com/openremote/openremote/wiki/User-Guide%3A-Custom-deployment)
- [Setting up an IDE](https://github.com/openremote/openremote/wiki/Developer-Guide%3A-Setting-up-an-IDE)
- [Working on the UI](Developer-Guide%3A-Working-on-the-UI)