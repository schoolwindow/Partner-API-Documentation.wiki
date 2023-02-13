# GET /api/partner/push_notifications/{:id}

### Resource URL: 
https://admin.schoolwindow.app/api/partner/push_notifications/{:id}

The ID in the resource URL is the one you’ll receive in the response after creating a push notification.

You’ll receive a list of recipients and their current status:

`Ok` means they received the notification.

`Opened` means they have opened the notification.

In the event of a push notification error, you will receive information as to why in the “issues” field.

### Resource Information:
* **Response Formats:** JSON
* **Requires Bearer Token:** Yes
* **Rate Limited:** Yes
* **Requests Per 1-minute window:** 10

### Example Response:

```JSON
{
   "status": 200,
   "push_notification": {
       "id": 180,
       "title": "title",
       "body": "body",
       "post_id": null,
       "client_id": 14,
       "user_id": null,
       "created_at": "2023-02-05T21:11:48.319Z",
       "updated_at": "2023-02-05T21:11:48.319Z",
       "sent_via_api": true,
       "partner_identifier": 1,
       "url": "https://schoolwindow.app",
       "notification_receipts": [
           {
               "id": 6175,
               "push_notification_id": 180,
               "receipt_token": "05d1f9f8-cbe0-445f-9f47-62d8c05059b6",
               "issues": null,
               "status": "opened",
               "created_at": "2023-02-05T21:11:55.614Z",
               "updated_at": "2023-02-05T21:11:59.747Z",
               "user_id": 2706
           },
           {
               "id": 6174,
               "push_notification_id": 180,
               "receipt_token": "c2915ae0-8cff-4b4e-8a4b-4a43c0dfd0bd",
               "issues": null,
               "status": "ok",
               "created_at": "2023-02-05T21:11:55.609Z",
               "updated_at": "2023-02-05T21:12:59.353Z",
               "user_id": 2040
           }
       ]
   }
}
```