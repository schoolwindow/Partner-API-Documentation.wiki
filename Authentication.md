Once you’re set up to use the Partner API you’ll receive a bearer token. This token has no expiry.

You’ll need to send the bearer token in the headers of every request you make: e.g. 

![image](https://user-images.githubusercontent.com/884310/218340021-78bd807e-4d85-4a2f-9b36-2f0342fafb3e.png)

This token is used to validate who you are and scopes the data you will receive.

The “client” referenced in this documentation refers to each client/customer of yours that holds an app with us.

The API will return a 200 status code if the request is successful, in the event of a 403/404 or 500 error you will receive a message stating why the request failed.
