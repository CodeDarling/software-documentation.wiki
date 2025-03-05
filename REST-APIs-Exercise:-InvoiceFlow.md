![REST API](https://github.com/CodeDarling/software-documentation/blob/4530173216069e293aa1e239e08f9e4a9c704d45/REST.png)


## **Description**
InvoiceFlow is a B2B SaaS platform that helps businesses manage and track invoices, payments, and client transactions. It allows companies to retrieve invoice records, filter them based on various parameters, and access financial insights through an API.


**API Endpoint: Retrieve Invoices**
- **HTTP Method:** GET
- **Endpoint:** /api/v1/invoices
- **Description:** This endpoint retrieves a list of invoices based on specific search criteria. The API allows filtering by invoice date, payment status, customer ID, and more.
- **Default Behavior:** If no filters are applied, the API returns all invoices from the last 30 days, sorted by invoice date in descending order.
- **Pagination:** The API supports paginated responses to limit the number of records returned per request.

**Example API Request:**
\
A company using InvoiceFlow wants to retrieve all paid invoices from January 2024, related to a specific customer ID, and limit the results to 25 invoices per page, sorted by due date in ascending order. 
\
\
**The request might look like this:**
\
_GET /api/v1/invoices?customer_id=12345&status=paid&start_date=2024-01-01&end_date=2024-01-31&limit=25&sort_by=due_date&sort_order=asc_

#### Expected API Response (MY ANSWER IN JSON)
```
{
  "invoices": [
    {
      "invoice_id": "INV-1001",
      "customer_id": "12345",
      "invoice_date": "2024-01-02",
      "due_date": "2024-01-15",
      "status": "paid",
      "amount": 1500.00,
      "currency": "USD"
    },
    {
      "invoice_id": "INV-1002",
      "customer_id": "12345",
      "invoice_date": "2024-01-10",
      "due_date": "2024-01-25",
      "status": "paid",
      "amount": 2300.00,
      "currency": "USD"
    }
  ],
  "pagination": {
    "current_page": 1,
    "total_pages": 2,
    "records_per_page": 25,
    "total_records": 30
  }
}
```
#### Query parameters (MY ANSWER)

|Parameter name |Type|Description|Required|Default value|Format/Allowed format|
| - | - | - | - | - | - |
|invoice_id|string|The id of the invoice written as letters and 4 digits|No|-|Format "INV-xxxx". Example: "INV-1234"|
|customer_id|integer|The id of the customer (5 digits)|No|-|Allowed format: 5 digits. Example: "12345"|
|invoice_date|date|Date of the invoice|No|-|Allowed format: YYYY-MM-DD|
|due_date|date|The date the invoice is due|No|-|Allowed format: YYYY-MM-DD|
|status|string|Payment status of the invoice|No|-|Valid formats: Paid, Unpaid|
|amount|integer|The invoice amount|No|-|Amount with two decimals|
|currency|string|The currency of the invoice|No|-|Valid format: USD|

#### Pagination parameters (MY ANSWER)
|Parameter|Type|Description|Required|Default Value|Allowed formats / Values|
| - | - | - | - | - | - |
|current_page|integer|The page number to retrieve|Optional|1|Postive integer|
|limit|integer|Number of records per page|Optional|50|Range: 1-100|
|sort_by|string|Defines sorting criteria|Optional|invoice_date|Allowed values: invoice_date, due_date, amount|
|sort_order|string|Sorting order of results|Optional|desc|Allowed formats: asc, desc|

### Example flow: (MY ANSWER)

**Request:** Client sends a request to the API with parameters such as page=2, limit=50 and sort_by="invoice_date"
\
**Response:** API returns a response which includes requested data along with pagination meta data, such as:

``` 
{
"invoices": [ ... ],  
"pagination": {  
"current_page": 2,  
"total_pages": 4,  
"records_per_page": 50,  
"total_records": 200,
}
}
```

_This exercise was created using ChatGPT. It can contain minor flaws._
