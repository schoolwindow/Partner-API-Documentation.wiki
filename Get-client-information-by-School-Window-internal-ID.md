# GET /api/partner/clients/{:id}

You can use this to get the information we store about the Client, including the Navigation Button ID you’ll need when sending push notifications relating to a specific URL.

Resource URL: 
https://admin.schoolwindow.app/api/partner/clients/{:id}

The ID in the URL refers to School Window's internal ID

### Resource Information:
- **Response Formats:** JSON
- **Requires Bearer Token:** Yes
- **Rate Limited:** Yes
- **Requests Per 1-minute window:** 10


#### Example Response:

```JSON
{
   "status": 200,
   "client": {
       "id": 14,
       "name": "Reed's School",
       "navigation_button": {
           "id": 311,
           "name": "Calendar",
           "url": "https://www.schoolwindow.app/calendar/reeds",
           "client_id": 14,
           "created_at": "2022-10-17T03:45:46.596Z",
           "updated_at": "2023-02-03T05:59:55.013Z"
       }
   }
}
```