# GET /api/partner/categories?client_id={:id}

So that users can easily find content relevant to their interests, each app filters social media posts by category. These are set by the client during onboarding, and are typically things like: music; sport; school news; or alumni news.

![Categories](https://v5.airtableusercontent.com/v1/15/15/1676268000000/0YaFi8LZAuJs22hN2ybbKQ/tq3akU6Daotqp0_sz9-ISyMEhTj7ijOoQgPYpIgL6ORuO4YViMHFAL2j8TsixIV5eSuK_Y_XXXHV47fgZxcAwm3UeUYKgN2keHJsEns-ju8/ZjxQRa-3iTh-a8eUIVglJYJZR22N-bD0udB42fF8JZI)

### Resource URL: 
https://admin.schoolwindow.app/api/partner/categories?client_id={:id}

This endpoint returns all of the categories available to an app.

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