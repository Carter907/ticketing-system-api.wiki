Create Ticket

Endpoint: POST /tickets/create

Headers:
```
    bingus_type: Custom header for request type
    content_type: Content type of the request
```
Request Body:
```
{
  "id": 1,
  "subject": "Unable to access email",
  "description": "User cannot log into their email account",
  "status": "not started"
}
```
Response:

{
  "id": 1,
  "subject": "Unable to access email",
  "description": "User cannot log into their email account",
  "status": "not started"
}

