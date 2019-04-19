## Visualization 

- Plot by date, allow scrolling through different time windows
- Plot by date, allow comparisons across months
- Plot by hour of day
- Plot by day of week

## Modeling

- Call darksky API to get forecast
- Use month, day of week, hour of day, and weather to generate bike count forecasts for
  + Next hour
  + Next day
  + Next week
- Track accuracy of forecasts and report metrics 

## Dashboard features

- Include tabs (maybe) for 'Explore Data' and 'Explore Models'
- Explore Data: could have a bunch of different ways to show trends, compare with last week, same week last year, or other trends. Don't want to put it all in the main view because could be visually cluttering
- Explore Models: Describe the three modeling approaches with some visuals to show how they differ in the predictions over the next month, for example. Could make some icons for Y ~ mx + b, a little robot with tree legs for random forest, a time series squiggle for the time series forecasting. Could also show historical accuracy of these models and how accurate their recent guesses have been for counts. 