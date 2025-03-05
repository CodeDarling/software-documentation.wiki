![JSON](https://github.com/CodeDarling/software-documentation/blob/4530173216069e293aa1e239e08f9e4a9c704d45/JSON.png)
# Exercise 1: Weather forecast for one day

**JSON file:**
```JSON
{
"date": "2024-09-01",
"description": "sunny",
"maxTemp": 22,
"minTemp": 20,
"windSpeed": 12,
"danger": false
}
```
## Documentation of Exercise 1

This JSON file represents one day of weather forecast data

| Element | Description | Type | Notes |
| ------- | ----------- | ---- | ----- |
| date    | Date of the forecast| String| Date format: YYYY-MM-DD| 
| description | Text description for the specific weather | String | Description can have these values: "sunny", "overcast", "partly cloudy", "raining" or "snowing" |
| maxTemp | The highest temperature | Number | In degrees Celcius |
| minTemp | The lowest temperature| Number| In degrees Celcius |
| windSpeed | The wind speed | Number| In kilometers per hour |
| danger | true if the weather conditions are dangerous, false if otherwise| Boolean| ---|


***

# Exercise 2: Weather forecast for 3 days

**JSON file:**
```JSON
{
"longitude": 47.60,
"latitude": 122.33,
"forecasts": [
{

"date": "2024-09-01",
"description": "sunny",
"maxTemp": 22,
"minTemp": 20,
"windSpeed": 12,
"danger": false
},
{
"date": "2024-09-02",
"description": "overcast",
"maxTemp": 21,
"minTemp": 17,
"windSpeed": 15,
"danger": false
},
{

"date": "2024-09-03",
"description": "raining",
"maxTemp": 20,
"minTemp": 18,
"windSpeed": 13,
"danger": false
}
]
}
```

## Documentation of Exercise 2
**The JSON file describes the elements in a three-day weather forecast**

| Element      | (Ind.) Element | Description | Type | Notes |
| -----------| - |----------- | ---- | ----- |
| longitude || Longitude of the location | Number | |
| latitude |  | Latitude of the location  | Number |  |
| forecast |  | forecast for the specific day | An Array of daily forecast Objects |  |
| | date | Date of the forecast| String| Date format: YYYY-MM-DD| 
| | description | Text description for the specific weather | String | Description can have these values: "sunny", "overcast", "partly cloudy", "raining" or "snowing" |
| | maxTemp | The highest temperature | Number | In degrees Celcius |
| | minTemp | The lowest temperature| Number| In degrees Celcius |
| | windSpeed | The wind speed | Number| In kilometers per hour |
| | danger | True if the weather conditions are dangerous, false if otherwise| Boolean| |


***

# Exercise 3: A Meeting request

**The JSON file:**
```JSON
{
"meeting" : {
"time": "2015-09-01 10:00",
"duration": 60,
"description": "2016 Strategic Planning Meeting",
"location": "Building 23, Room 206",
"reminder": 15,
"invitees": ["michael@example.com", "thelma@example.com",
"david@example.com", "leon@example.com"]
}
}
```

## Documentation of Exercise 3

**This table describes a meeting request sent**

| Element    | (Ind.) Element | Description | Type | Required | Notes |
| -----------| ----------------|------------ | ---- | -------- | ----- |
| Meeting |-| Top-level| Meeting data object|-| Required |
| | time| Day and time. Time is GMT | String| Required | Time format is YYYY-DD-MM HH:SS|
| | duration | Duration of the meeting in minutes | Number | Required | - |
| | description | The agenda of the meeting | String | Required | - | 
| | location    | The location of the meeting | String | Optional | "" |
| | reminder | How many minutes before the meeting a reminder event should take place | Number | Optional | Default is: 10 minutes |
| | invitees | List of email addresses of people invited | Array of string | Optional | strings should be valid email adresses. Default is an empty array |