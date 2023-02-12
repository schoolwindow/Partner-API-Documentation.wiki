# POST /api/partner/push_notifications

### Resource URL: 
https://admin.schoolwindow.app/api/partner/push_notifications

This endpoint can send a push notification about either a specific post or URL depending on the request body

The request body expects, amongst other things user types and entity ids. When these are provided, only users who have these selected will receive the notification.

At least one user type is required, and entities are optional.

### Resource Information:
* **Response Formats:** JSON
* **Requires Bearer Token:** Yes
* **Rate Limited:** Yes
* **Requests Per 1-minute window:** 10

Expected Request Body when sending a Push Notification related to a post:

```JSON
{
   "client_id": {school windows internal client id}
   "post_id": {school windows internal post id},
   "push_notification": {
       "title": "body text",
       "body": "title text",
       "user_type_ids": [106], // note these are example user type ids
       "entity_ids": []
   }
}
```

Expected Request Body when sending a Push Notification related to a URL:

```JSON
{
   "client_id": {school windows internal client id}
   "url": "https://schoolwindow.app",
   "push_notification": {
       "title": "body text",
       "body": "title text",
       "user_type_ids": [106], // note these are example user type ids
       "entity_ids": []
   }
}
```

### Example Response:

```JSON
{
   "status": 200,
   "push_notification": {
       "id": 184,
       "title": "title text",
       "body": "body text",
       "post_id": null,
       "client_id": 14,
       "user_id": null,
       "created_at": "2023-02-05T22:57:58.734Z",
       "updated_at": "2023-02-05T22:57:58.734Z",
       "sent_via_api": true,
       "partner_identifier": 1,
       "url": "https://schoolwindow.app"
   }
}
```