# GET /api/partner/entities?client_id={:id}

### Resource URL: 
https://admin.schoolwindow.app/api/partner/entities?client_id={:id}

This endpoint returns all of the entities available to an app

### Resource Information:
- **Response Formats:** JSON
- **Requires Bearer Token:** Yes
- **Rate Limited:** Yes
- **Requests Per 1-minute window:** 10

### Example Response:

```JSON
{
   "status": 200,
   "entities": [
       {
           "id": 147,
           "name": "entity",
           "client_id": 14,
           "created_at": "2023-02-05T23:09:33.837Z",
           "updated_at": "2023-02-05T23:09:33.837Z"
       }
   ]
}
```