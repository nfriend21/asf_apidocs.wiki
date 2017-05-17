## Authentication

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
