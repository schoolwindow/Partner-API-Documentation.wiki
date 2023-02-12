# GET /api/partner/categories?client_id={:id}

### Resource URL: 
https://admin.schoolwindow.app/api/partner/categories?client_id={:id}

This endpoint returns all of the categories available to an app

### Resource Information:
- **Response Formats:** JSON
- **Requires Bearer Token:** Yes
- **Rate Limited:** Yes
- **Requests Per 1-minute window:** 10

### Example Response:

```JSON
{
   "status": 200,
   "categories": [
       {
           "id": 249,
           "name": "Sport",
           "created_at": "2022-10-18T21:54:36.713Z",
           "client_id": 14
       },
       {
           "id": 250,
           "name": "Alumnae News",
           "created_at": "2022-10-18T21:54:48.731Z",
           "client_id": 14
       },
       {
           "id": 245,
           "name": "School News",
           "created_at": "2022-10-11T00:28:04.892Z",
           "client_id": 14
       }
   ]
}
```