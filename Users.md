### GET /api/v1/users

Get details for a multiple users

**Parameters**

| Name    | Required | Notes |
| ----    |   :--:   | ----- |
| filter  | required | can filter by id or email

**Request**

`POST /api/v1/users`

*Sample body*

```
{
 "data": {
   "attributes": {
       "external_ids": {
         "insight": "test123",
         "workday": null
       },
       "candidate_status": "offer_accepted",
       "first_name": "John",
       "last_name": "Smith",
       "email": "test123@xpand.io",
       "start_date": "2020-09-08",
       "legal_entity": "CIG",
       "cost_center_id":"30314",
       "employee_type": "Intern",
       "blocked": false,
       "relocation_type":"none",
       "office_location_id": {
         "workday":"CHICAGO"
       },
     "recruiter_ids": { 
       "recruiter": {"workday": '45678'}, 
       "recruiting_coordinator": {"workday":'87654'}
     }, 
   }
 }
}
```

**Sample response**
```
{
  "data": {
      "id": "5f7ba86ea51d9f356153c995",
      "type": "users",
      "attributes": {
          "created_at": "2020-10-05T23:12:46Z",
          "updated_at": "2020-10-05T23:12:46Z",
          "first_name": "John",
          "last_name": "Smith",
          "email": "redacted+test123-at-xpand.io@xpand.io",
          "start_date": "2020-09-08",
          "home_address": null,
          "external_ids": {
              "insight": "test123",
              "workday": null
          },
          "badge_photo": null,
          "blocked": false,
          "reason_blocked": null,
          "candidate_status": "offer_accepted",
          "cost_center_id": "30314",
          "job_profile_id": null,
          "relocation_type": "none",
          "legal_entity": "CIG",
          "recruiter_ids": {}
      }
  }
}
```

### GET /api/v1/users/:id

Get details for a single user. The id can be an Xpand ID, or an external ID in the format `external_service=external_id`, for example `GET /api/v1/users/workday=123456`

**Sample response**
```
{
  "data": {
    "id": "56d0d9807661670f29080000",
    "type": "users",
    "attributes": {
      "first_name": "Joe",
      "last_name": "User",
      "email": "joe.user@domain.com",
      "start_date": "2012-03-20",
      "external_ids": {
        "jobvite": "123",
        "workday": "abc"
      }
    }
  }
}
```

**Sample cURL request**

`curl -i -H "Authorization: Token YOUR_API_KEY" -H "Content-Type: application/json" -X GET "https://subdomain.xpand.io/api/v1/users/55c6463369702d2181950000"`

---
### POST /api/v1/users

Create a new user

**Parameters for user object**

| Name         | Required | Notes |
| ----         |   :--:   | ----- |
| email        | required |
| work_email
| first_name   | required |
| middle_name
| last_name    | required |
| title        |          | Job title
| start_date   | required | format: YYYY-MM-DD |
| phone        |
| home_address |          | Hash with any of these fields: `line_1`, `line_2`, `city`, `state`, `country`, `postal_code`                             
| hire_type
| employee_type
| external_ids |          | Hash where key is name of external service, e.g. `{"workday": "123456", "oracle": "123456", "success_factors": "123456"}`

**Sample Input**
```
{
  "data": {
    "attributes": {
      "first_name": "Joe",
      "last_name": "User",
      "email": "joe.user@domain.com",
      "start_date": "2012-03-20",
      "home_address": {
        "line_1": "123 Main Street, Townsville PA 19103"
      },
      "external_ids": {
        "workday": "123456"
      }
    }
  }
}
```

**Sample Response**
```
{
  "data": {
    "id": "56d0d9807661670f29080000",
    "type": "users",
    "attributes": {
      "first_name": "Joe",
      "last_name": "User",
      "email": "joe.user@domain.com",
      "start_date": "2012-03-20",
      "home_address": {
        "line_1": "123 Main Street, Townsville PA 19103"
      }
    }
  }
}
```

**Sample cURL request**

`curl -i -H "Authorization: Token YOUR_API_KEY" -H "Content-Type: application/json" -X POST -d '{"data": { "attributes": {"first_name": "Joe", "last_name": "User", "email": "joe.user@domain.com", "start_date": "2012-03-20"}}}' "https://subdomain.xpand.io/api/v1/users"`

---
### PATCH /api/v1/users/:id

Update a user

**Parameters for user object**

Same as for [create](https://github.com/xpand-io/api-docs/wiki/Users#post-apiv1users)

**Sample Input**

Same as for [create](https://github.com/xpand-io/api-docs/wiki/Users#post-apiv1users)

**Sample response**

Same as for [create](https://github.com/xpand-io/api-docs/wiki/Users#post-apiv1users)

**Sample cURL request**

`curl -i -H "Authorization: Token YOUR_API_KEY" -H "Content-Type: application/json" -X PATCH -d '{"data": {"attributes": {"first_name": "Updated Joe", "last_name": "Updated User"}}}' "https://subdomain.xpand.io/api/v1/users/56d0b74f69702d62f4000000"`
