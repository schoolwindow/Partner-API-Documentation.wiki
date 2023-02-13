# POST /api/partner/push_notifications

App admins can create push notifications and send them to different usertypes. When clicked by a user, push notifications open the app to either a specific social media post or URL. The admin enters a title and body for each push notification.

![Push notification](https://v5.airtableusercontent.com/v1/15/15/1676268000000/LgNJUhd2FxgukKOHyGPrkw/AiMb2crs2ddvkH5fmthBu_8zEBRJmjk2-VH8Be6UQjw-4jgbPIJJpe2Aj7nvn8F8o79p0AGw9yKfYI7MRFCsfbOL73oq5w_81Ld_SC4zy0Q/hq-so_OHy1mNmbWXNc-aSOIqvigixihoQtsu6eHN1HI)

### Resource URL: 
https://admin.schoolwindow.app/api/partner/push_notifications

This endpoint can send a push notification that will open the app to either a specific social media post or URL, depending on the request body.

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