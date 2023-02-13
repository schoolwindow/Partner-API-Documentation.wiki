# GET /api/partner/clients/{:id}

You can use this to get the information we store about the Client, including the navigation button ID you’ll need when sending push notifications about a navigation button.

Resource URL: 
https://admin.schoolwindow.app/api/partner/clients/{:id}

The ID in the URL refers to School Windows internal ID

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
       "name": "Duncans Test",
       "navigation_button": {
           "id": 311,
           "name": "About the SSCA",
           "url": "https://stuartholmealumnae.com/",
           "client_id": 14,
           "created_at": "2022-10-17T03:45:46.596Z",
           "updated_at": "2023-02-03T05:59:55.013Z"
       }
   }
}
```