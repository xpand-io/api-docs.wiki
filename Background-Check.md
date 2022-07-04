### POST api/v1/background_check_reports/#{vendor}

This API allows background check vendors to push the status updates when there is an update in the BGC system.

**Sample Input Offer Accepted**
```
{
 "data": {
   "attributes": {
       {
         "RequestIds": [266]
       }
     }
   }
}
```

**Sample Response**
```
{
  "data": {
    "attributes": {
       
    }
  }
}
```

**Sample cURL request for BGC updates**

```
curl -v -X POST https://domain-staging.xpand.io/api/v1/users -H "Content-Type: application/json" -H 'Accept: application/json' -H "Authorization: Token YOUR_API_KEY" -d '
{
"data": {
  "attributes": {
    {
      "RequestIds": [266]
    }
  }
}'
```