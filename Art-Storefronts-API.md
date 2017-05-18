## Webhooks

Art Storefronts allows you to subscribe to automatic order notifications via webhooks.  You can set up a webhook within the Site Manager of your ASF Website, in the Integrations section.

There, you will want to enter in the URL that you would like the notifications to be sent to.  Once you do this, upon receiving your next order, you will receive a notification with JSON data to the specified URL.  

The JSON data that you receive will exactly replicate the JSON file that you are currently able to download in the Orders section, when exporting orders as JSON.  If you would like to see the most recent example of the JSON data that you can expect to receive, please go export a file as JSON within the Orders section of your site manager.

## Authentication

Art Storefronts also allows you to query the API in order to list orders, find out details of a specific order, or find out the details of a specific order callback.

Before querying the API, you must first secure an authentication token.
You can request an authentication token by posting your Art Storefronts username and password (from your user account) to /api/v1/authentication_token.

```bash
curl -i \
    -X POST \
    -H "Accept: application/json" \
    -H "Content-Type: application/json" \
    -d '{"username":"<your-username>", "password":"<your-password>"}' \
    http://www.artstorefronts.com/api/v1/authentication_token
```

if the request is successful you result should be json data resembling this.

```bash
{
  "data": {
    "username": "<your-username>",
    "secret": "UQdXdxAcT3TluA7afbs0sBg7uZewM6xr5m-xhsCBpG8",
    "secret_id": "77762514a5582b13"
  }
}
```

you will need to provide the secret and secret_id values from this result as parameters for each subsequent request. 


```bash
curl -i \
    -X GET \
    -H "Accept: application/json" \
    -H "Content-Type: application/json" \
    http://www.artstorefronts.com/api/v1/websites/402/orders?secret=UQdXdxAcT3TluA7afbs0sBg7uZewM6xr5m-xhsCBpG8&secret_id=77762514a5582b13
```

see http://apidocs.artstorefronts.com/ for more detailed documentation
