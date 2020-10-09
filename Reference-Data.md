##  Office Location

### GET /api/v1/office_locations
Get details of all the office locations

**Sample requests**

`GET /api/v1/office_locations`

**Sample response**
```
{
  "data": [
    {
      "id": "5ee1862b9211cd305d39f23a",
      "type": "office_locations",
      "attributes": {
        "created_at": "2020-06-11T01:17:31Z",
        "updated_at": "2020-06-11T01:17:31Z",
        "active": true,
        "address1": "46th Street",
        "address2": null,
        "address3": null,
        "city": "New York",
        "state": "New York",
        "country": "United States",
        "external_ids": {
            "workday": "abc"
        }
      }
    }
  ]
}
```

**Sample cURL request**

`curl -i -H "Authorization: Token YOUR_API_KEY" -H "Content-Type: application/json" -X GET "https://subdomain.xpand.io/api/v1/office_locations"`