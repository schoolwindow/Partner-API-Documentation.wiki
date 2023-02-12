# GET /api/partner/posts?client_id={:id}

### Resource URL: 
https://admin.schoolwindow.app/api/partner/posts?client_id={:id}

This endpoint returns all of the posts related to an app, for now, it’s a dump of all posts from all time, we may need to add pagination in the future.

### Resource Information:
- **Response Formats:** JSON
- **Requires Bearer Token:** Yes
- **Rate Limited:** Yes
- **Requests Per 1-minute window:** 10

### Example Response:

```JSON
{
   "status": 200,
   "posts": [
       {
           "id": 88929,
           "profile_id": 690,
           "content": "Stuartholme - School of the Sacred Heart - Latest News: http://t.co/ivrZcgs5",
           "posted_at": "2012-06-18T01:35:09.000Z",
           "media": [],
           "hashtags": {},
           "platform": "twitter",
           "category_id": 245,
           "direct_url": "https://www.twitter.com/Stuartholmescho/statuses/214531664079106048",
           "links_in_content": "http://t.co/ivrZcgs5",
           "opengraph_data": {
               "url": "http://t.co/ivrZcgs5",
               "type": null,
               "image": "https://stuartholme.com/wp-content/themes/StuartholmeSchool/images/logo.png",
               "title": "Page not found - Stuartholme School",
               "description": "Page not found - Stuartholme School | A School of the Sacred Heart"
           },
           "profile": {
               "id": 690,
               "provider": "Twitter",
               "name": "Stuartholmescho",
               "client_id": 14,
               "display_name": "Stuartholme School",
               "profile_image": "https://pbs.twimg.com/profile_images/378800000117100017/fab0b895fcdb0f5fb3daf04d8c7abee8_normal.jpeg",
               "category_id": 245,
               "identifier": null
           }
       },
     …
   ]
}
```