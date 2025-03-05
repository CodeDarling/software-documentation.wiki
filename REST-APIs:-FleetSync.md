![RESTful api banner](https://github.com/CodeDarling/software-documentation/blob/4530173216069e293aa1e239e08f9e4a9c704d45/REST.png)
## Description

FleetSync is a B2B SaaS platform that helps logistics companies track and manage their fleet vehicles in real time. This assignment involves documenting the API endpoint used to look up vehicle trip records based on specific query parameters

***

### API Endpoint: Retrieve Vehicle Trip Records
- HTTP Method: GET
- Endpoint: /api/v1/trips
- Description: Retrieves trip records for vehicles based on the provided query parameters.

#### Document the API call (MY ANSWERS)

The FleetSync API returns trip data for a specified FleetSync vehicle during or over a given time period, using various query parameters in a JSON format. The data returned includes information such as trip status, dates and pagination details.

#### Description of the parameters:
- **start_date:** Returns all trips started at the specified date
- **end_date:** The end date of the trips specified by date. Date must be later than start date.
- **status:** Filters trips based on their status. Valid values are 'completed', 'ongoing', 'cancelled'. Default is 'completed' if no value is specified.
- **limit:** Limits the number of trips returned in the response. Used for pagination. Default value = 50. Maximum allowed value = 100.
- **sort_by:** Sorting criteria. Default is start date.
- **sort_order:** Sorting criteria. Returns the results in a specified order. Default is ASC.

#### Example API Request (MY ANSWER)

```
GET https://api.fleetsync.com/api/v1/trips?vehicle_id=VHC12345&start_date=2024-01-01&end_date=2024-01-07&status=completed&limit=20&sort_by=start_date&sort_order=desc
```

#### Example API JSON Response (MY ANSWERS)

First attempt:
```

{
“start_date”: 2024-02-23,
“status”: completed,
“pagination”: {
“current page”: 1,
“total pages”: 5,
“records per page”: 50,
“total records”: 200
}
}
```
Second attempt: Expanded JSON (with input from ChatGPT)

```
{
  "trips": [
    {
      "vehicle_id": "VHC12345",
      "trip_id": "TRIP-1001",
      "start_date": "2024-02-23",
      "end_date": "2024-02-23",
      "status": "completed",
      "distance": "350 km"
    },
    {
      "vehicle_id": "VHC12345",
      "trip_id": "TRIP-1002",
      "start_date": "2024-02-24",
      "end_date": "2024-02-24",
      "status": "completed",
      "distance": "400 km"
    }
  ],
  "pagination": {
    "current_page": 1,
    "total_pages": 5,
    "records_per_page": 50,
    "total_records": 200
  }
}
```

#### Documented Query Parameters

|Parameter|Type|Description|Required/Optional|Format/Values|
|-|-|-|-|-|
|vehicle_id|string|The Unique identifier for a vehicle. Must be an alphanumeric format|Required|Example: "VHC12345"|
|start_date|string|End date for the trip records|Optional|Format: YYYY-MM-DD|
|end_date|string|End date for the trip records. Must be after start_date|Optional|Format: YYYY-MM-DD|
|status|string|Filters trips by status (completed, ongoing, cancelled) Default is 'completed' |Optional|Allowed values: "completed", "ongoing", "cancelled"|
|limit|integer|Number of records to return in one response. Default value is 50|Optional|Min: 1, Max: 100|
|sort_by|string|Defines sorting criteria. Default is start_date|Optional|Allowed values: "start_date", "end_date", "distance"|
|sort_order|string|Sorting order of the results. Default is 'Asc'|Optional|Allowed values: "asc", "desc"|

