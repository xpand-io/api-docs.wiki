### GET /api/v1/users

Get details for a multiple users

**Parameters**

| Name    | Required | Notes |
| ----    |   :--:   | ----- |
| filter  | required | can filter by id or email

**Sample requests**

`GET /api/v1/users?filter[email]=jon@foo.bar,dave@foo.bar`

`GET /api/v1/users?filter[id]=56d0d9807661670f29080000,56d0d9807661670f29080001`

**Sample response**
```
{
  "data": [
    {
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
    }, {
      "id": "56d0d9807661670f29080001",
      "type": "users",
      "attributes": {
        "first_name": "Jen",
        "last_name": "User",
        "email": "jen.user@domain.com",
        "start_date": "2012-03-23"
      }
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

| Name              | Required | Type   | Notes |
| ----              |   :--:   | -----  | ----- |
| email             | required | String | Must be a valid email address
| work_email        |          | String | Must be a valid email address
| first_name        | required | String | Alphabetic characters only
| middle_name       |          | String | Alphabetic characters only
| last_name         | required | String | Alphabetic characters only
| start_date        | required | String | format: YYYY-MM-DD |                           
| hire_type         |          | String
| employee_type     |          | String | Accepted values: Intern, Regular
| candidate_status  |          | String | Accepted values: offer_accepted, pre_offer
| legal_entity      |          | String
| cost_center_id    |          | String
| blocked           |          | Boolean| Disable a user account in Xpand
| reason_blocked    |          | String | A brief description of why the user why the user account is being disabled in Xpand
| external_ids      | required | Hash   | Hash where key is name of external service, e.g. `{"workday": "123456", "oracle": "123456", "success_factors": "123456"}` (For workday, Employee ID is used)
| office_location_id| required | Hash   | Hash where key is name of external service, e.g. `{"workday": "CHICAGO", "oracle": "New_York" (There must be an office location in Xpand with a matching employee id)
| recruiter_ids     | required | Hash   | Hash where key is name of external service, e.g. `{"workday": "123456", "oracle": "123456", "success_factors": "123456"}` (There must be a recruter in Xpand or Workday with a matching employee id)


**Sample Input**
```
{
 "data": {
   "attributes": {
       "external_ids": {
         "insight": "test123",
         "workday": null
       },
       "candidate_status": "offer_accepted",
       "first_name": "Joe",
       "last_name": "User",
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

**Sample Response**
```
{
  "data": {
    "id": "5f7ba86ea51d9f356153c995",
    "type": "users",
    "attributes": {
        "created_at": "2020-10-05T23:12:46Z",
        "updated_at": "2020-10-05T23:12:46Z",
        "first_name": "Joe",
        "last_name": "User",
        "email": "test123@xpand.io",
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

**Sample cURL request**

```
curl -v -X POST https://citadel-staging.xpand.io/api/v1/users -H "Content-Type: application/json" -H 'Accept: application/json' -H "Authorization: Token LrK2KR555aLh3PBYFTtZQ6VX" -d '
{
"data": {
  "attributes": {
    "external_ids": {
      "insight": "test123", 
      "workday": nil
    }, 
    "candidate_status": "pre_offer", 
    "first_name": "Joe", 
    "last_name": "User", 
    "email": "test123@xpand.io", 
    "start_date": "2100-01-01", 
    "legal_entity": "CS1", 
    "recruiter_ids": {
      "recruiter": {"workday": "012599"}, 
      "recruiting_coordinator": {"workday": "018004"}
    }, 
    "employee_type": "Regular", 
    "blocked": false}
  }
}'
```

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

Same as for [create](https://github.com/xpand-io/api-docs/wiki/Users#post-apiv1users)
