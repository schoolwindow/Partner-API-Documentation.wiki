# GET /api/partner/clients/partner/{:id}

For security, School Window gives you an internal partner ID with permissions to access your Clients' information.

### Resource URL: 
https://admin.schoolwindow.app/api/partner/clients/partner/{:id}

The ID in the URL refers to the internal partner ID School Window has given you. You can use this endpoint to discover School Window's internal Client IDs.

School Window's internal Client ID is required to make calls for all other endpoints. It is recommended you store this once and re-use it. This value will never change.

You can use this to get the information we store about the Client, including the navigation button ID you’ll need when sending push notifications relating to a specific URL.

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