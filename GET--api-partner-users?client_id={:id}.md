# GET /api/partner/users?client_id={:id}

### Resource URL: 
https://admin.schoolwindow.app/api/partner/users?client_id={:id}

This endpoint returns all users who have installed the app, along with their information.

### Resource Information:
- **Response Formats:** JSON
- **Requires Bearer Token:** Yes
- **Rate Limited:** Yes
- **Requests Per 1-minute window:** 10

### Example Response:

```JSON
{
   "status": 200,
   "users": [
       {
           "id": 2706,
           "name": "Sam Cambridge",
           "email": "sam.cambridge@gmail.com",
           "gdpr_consent": true,
           "created_at": "2022-07-20T21:18:12.060Z",
           "sessions_count": 206,
           "total_sessions_duration_in_seconds": 38645,
           "user_types": [
               {
                   "id": 106,
                   "name": "alumna",
                   "nice_name": "Alumna",
                   "created_at": "2022-04-07T21:16:10.817Z",
                   "client_id": 14
               },
               {
                   "id": 111,
                   "name": "parent",
                   "nice_name": "Parent",
                   "created_at": "2022-04-10T02:38:53.825Z",
                   "client_id": 14
               }
           ],
           "categories": [
               {
                   "id": 245,
                   "name": "School News",
                   "created_at": "2022-10-11T00:28:04.892Z",
                   "client_id": 14
               }
           ]
       },
       {
           "id": 2749,
           "name": "Kate",
           "email": "kate@schoolwindow.app",
           "gdpr_consent": true,
           "created_at": "2022-08-07T10:21:19.396Z",
           "sessions_count": 5,
           "total_sessions_duration_in_seconds": 51,
           "user_types": [
               {
                   "id": 109,
                   "name": "student",
                   "nice_name": "Student",
                   "created_at": "2022-04-07T21:17:07.992Z",
                   "client_id": 14
               }
           ],
           "categories": []
       },
       {
           "id": 2040,
           "name": "Dunc",
           "email": "duncan@schoolwindow.app",
           "gdpr_consent": true,
           "created_at": "2022-04-07T21:17:28.302Z",
           "sessions_count": 180,
           "total_sessions_duration_in_seconds": 9384,
           "user_types": [
               {
                   "id": 106,
                   "name": "alumna",
                   "nice_name": "Alumna",
                   "created_at": "2022-04-07T21:16:10.817Z",
                   "client_id": 14
               }
           ],
           "categories": [
               {
                   "id": 245,
                   "name": "School News",
                   "created_at": "2022-10-11T00:28:04.892Z",
                   "client_id": 14
               }
           ]
       }
   ]
}
```