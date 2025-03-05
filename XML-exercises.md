![xml banner](https://github.com/CodeDarling/software-documentation/blob/4530173216069e293aa1e239e08f9e4a9c704d45/XML.png)
# Exercise 1: One-day weather forecast

```XML
<?xml version="1.0" encoding="UTF-8"?>
<dailyForecast>
 <date>2024-09-01</date>
 <description>sunny</description>
 <maxTemp unit="C">22</maxTemp>
 <minTemp unit="C">20</minTemp>
 <windSpeed unit="kph">10</windSpeed>
 <danger unit="false"/>
</dailyForecast>
```

## Documentation of Exercise 1

| Element |  | Description | Type | Notes |
| ------- | ------------ |----------- | ---- | ----- |
| dailyForecast |  |top-level | daily forecast data |  | 
|  | date | Date of the day | String | Format: YYYY-MM-DD |
|  | description | The weather forecast | String | Description can have these values: "sunny", "overcast", "partly cloudy", "raining" or "snowing" 
|  | maxTemp | The highest temperature | Number | In degrees Celcius |
|  | minTemp | The lowest temperature| Number| In degrees Celcius |
|  |windSpeed | The wind speed | Number| In kilometers per hour |
|  | danger | true if the weather conditions are dangerous, false if otherwise| Boolean| |


***

# Exercise 2: TV Program recording

```XML
<?version="1.0" encoding="UTF-8"?>
<recordTV>
<when date="2015-06-01" time="18:00" format="24"/>
<duration hours="1.5"/>
<station channel="54"/>
</recordTV>
```

## Documentation of Exercise 2

| Element |  |  | Description | Type | Required | Notes |
| --------| ------- | ------- |-------------|------|--------- | ----- |
|recordTV |  |  | Top-level   | TV & program data | Required | - |
|  | when |  | The day and time of the recording | Date and time data | Required | - |
|  |  | date | The date | String | Optional | Format: YYYY-MM-DD. Default is today's date |
|  |  | time | Time the program begins | String | Required | Format: HH:MM with AM or PM afterwards for hour format |
|  |  | format | Format of time - either 12 or 24 | Number | Required | Valid values: 12 or 24 |
|  | duration |  | Lenght of the TV program | Number data | Required | |
|  |  | hours | Number of hours | Number | Required | |
|  | station |  |  | Station data| Required | |
|  |  | channel | The channel to record the content from | Number | Required | |


***

# Exercise 3: Temperature and humidity 

```XML
<?xml version="1.0" encoding="UTF-8"?>
<dailyData>
<date>2015-06-01</date>
<hourlyData>
<time>10:00</time>
<device>
<id>34</id>
<temperature>70</temperature>
<humidity>11</humidity>
</device>
<device>
<id>35</id>
<temperature>72</temperature>
<humidity>12</humidity>
</device>
...
</hourlyData>

<hourlyData>
<time>11:00</time>
<device>
<id>34</id>
<temperature>71</temperature>
<humidity>10</humidity>
</device>
...
</hourlyData>
...
</dailyData>
```

Notes:

- Time is local time
- Temperature is in degrees Fahrenheit
- Humidity is percentage

## Documentation of Exercise 3 (separate XML tables)

**Top Level**
| Element | Description | Type |
|---------|-------------|------|
| dailyData | Temperature and humidity for one day | [dailyData](#dailyData) element |


**< dailyData ><a id="dailyData"></a>** : Represents humidity for one day
| Element | Description | Type | Notes |
| --------| ------------| -----| ------|
| date | The day the temperature is taken | String | Format: YYYY-MM-DD |
| hourlyData | Temperature and humidity for 1 hour | [hourlyData](#hourlyData) element | |


**< hourlyData ><a id="hourlyData"></a>** : Represents temperature for the current hour
| Element | Description | Type | Notes |
|---------|-------------|------|-------|
| time | the hourly time-data | String | Format: HH:MM |
| device | One or more objects with data from each device | [device](#device)-element | |


**< device ><a id="device"></a>** : Contains temperature and humidity data from any device
| Element | Description | Type | Notes | 
| --------|-------------|------|-------|
| id | The device ID | Number | |
| temperature | The measured temperature in Fahrenheit | Number | |
| humidity | The measured temperature in humidity % | Number | |