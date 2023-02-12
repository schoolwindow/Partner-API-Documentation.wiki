# GET /api/partner/user_types?client_id={:id}

### Resource URL: 
https://admin.schoolwindow.app/api/partner/user_types?client_id={:id}

This endpoint returns all of the user types available to an app

### Resource Information:
- **Response Formats:** JSON
- **Requires Bearer Token:** Yes
- **Rate Limited:** Yes
- **Requests Per 1-minute window**: 10

### Example Response:

```JSON
{
   "status": 200,
   "user_types": [
       {
           "id": 106,
           "name": "alumna",
           "nice_name": "Alumna",
           "created_at": "2022-04-07T21:16:10.817Z",
           "client_id": 14
       },
       {
           "id": 109,
           "name": "student",
           "nice_name": "Student",
           "created_at": "2022-04-07T21:17:07.992Z",
           "client_id": 14
       },
       {
           "id": 110,
           "name": "staff",
           "nice_name": "Staff",
           "created_at": "2022-04-10T02:38:34.616Z",
           "client_id": 14
       },
       {
           "id": 113,
           "name": "prospective_parent",
           "nice_name": "Prospective parent",
           "created_at": "2022-04-10T02:39:16.136Z",
           "client_id": 14
       },
       {
           "id": 111,
           "name": "parent",
           "nice_name": "Parent",
           "created_at": "2022-04-10T02:38:53.825Z",
           "client_id": 14
       },
       {
           "id": 165,
           "name": "friend",
           "nice_name": "Friend",
           "created_at": "2022-10-11T00:23:19.412Z",
           "client_id": 14
       }
   ]
}
```
