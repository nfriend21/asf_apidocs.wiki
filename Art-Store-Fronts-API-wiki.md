
see also http://apidocs.artstorefronts.com/

## authentication


```bash
curl -i \
    -X POST \
    -H "Accept: application/json" \
    -H "Content-Type: application/json" \
    -d '{"username":"<your-username>", "password":"<your-password>"}' \
    http://www.lvh.me:3000/api/v1/authentication_token
```


```bash
{
  "data": {
    "username": "<your-username>",
    "secret": "UQdXdxAcT3TluA7afbs0sBg7uZewM6xr5m-xhsCBpG8",
    "secret_id": "77762514a5582b13"
  }
}
```