**Description:**
\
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
**_The request might look like this:_**
\
GET /api/v1/invoices?customer_id=12345&status=paid&start_date=2024-01-01&end_date=2024-01-31&limit=25&sort_by=due_date&sort_order=asc

Expected API Response (JSON Example):
`{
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
`
