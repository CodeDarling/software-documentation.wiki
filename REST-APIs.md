# 1 Query Parameters 

### Description
With a **GET** lookup, the server returns a list of bugs for quality assurance. By using query parameters, you can choose which bugs that will be returned

**Documentation parameters: None is required. Default is all.**

- startDate 
- endDate 
- priority
- severity
- status
- start
- total

### Documentation overview

| Parameter | Description | Type | Required | Notes |
| ----- | ----- | ----- | ----- | ---- |
|**startDate** | Start date the bug was created | Date| Optional | Date format is YYYY-MM-DD | 
|**endDate** | End date for when the bug created | Date | Optional | Date format is YYYY-MM-DD |
|**priority** | How important the bug is | Integer | Optional | Value range: 1-4 where 1 = high prio and 4 = lowest prio |
|**severity** | How severe the bug's impact is | Integer | Optional | Value range: 1-4 where 1 = highest and 4 = lowest |
|**status** | Current status of the bug | String  | Optional | Valid values: Open, Closed, Duplicate, Notabug |
|**start** | The starting index of bugs to return in a call | Integer | Optional | For pagination: Zero is the first bug on the list. Default is zero|
|**total** | the total number of bugs to return in a call | Integer | Optional | For pagination: The total number of bugs to return minus the start value|

### Example URL

GET https://api.example.com/bug?startDate=2020-0202&endDate=2020-0303&priority=2&severity=3&status=open&start=0&total=20

***

# 2 Headers 

### Description
Document the headers for a photo sharing software when requests are sent to the servers via the **POST** command

### Documenation overview

|Header name | Description | Required | Values |
|-----|-----|-----|-----|
|**Content-Type**| File format of the photo | Optional | Valid values: image/jpeg and image/gif. Default value is image/jpeg|
|**Accept** | Format of the returned data | Optional | Valid values: application/json and application/xml Default value is application/json |
|**Bearer** | Authorization is specified with a query parameter |- | - |

### Example URL

- Server adress is myawesomewebsite.com/api/v1
- Method is POST
- "example_photo" is the data resource
- Content type: image/jpeg
- Accept: application/json

POST body is the image to upload:
\
**POST** https://myawesomewebsite.com/api/v1/example_photo

The request uploads a photo and returns data in JSON format



