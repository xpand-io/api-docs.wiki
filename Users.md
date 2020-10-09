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
        "address1": "400 S. LaSalle St.",
        "address2": null,
        "address3": null,
        "city": "Chicago",
        "state": "Illinois",
        "country": "United States",
        "external_ids": {
            "workday": "LOCATION-3-67"
        }
      }
    }
  ]
}
```

**Sample cURL request**

`curl -i -H "Authorization: Token YOUR_API_KEY" -H "Content-Type: application/json" -X GET "https://subdomain.xpand.io/api/v1/office_locations"`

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

| Name              | Required | Type   | Notes | Validation messages
| ----              |   :--:   | -----  | ----- | -----
| email             | required | String | Must be a valid email address. Must be unique for each user. | <ul><li>Missing required params:  email</li> <li>Email address already exists</li> <li>Email address invalid: joe@example</li></ul>
| work_email        |          | String | Must be a valid email address. Must be unique for each user. | <ul><li>Email address already exists</li> <li>Email address invalid: joe@work-example</li></ul>
| first_name        | required | String | Must not contain numbers or special characters               | <ul><li>Missing required params:  first_name</li> <li>Invalid characters in first name: John1</li></ul>
| middle_name       |          | String | Must not contain numbers or special characters               | <ul><li>Invalid characters in middle name: Sue&</li></ul>
| last_name         | required | String | Must not contain numbers or special characters               | <ul><li>Missing required params:  last_name</li> <li>Invalid characters in last name: Smith$</li></ul>
| start_date        | required | String | Format: YYYY-MM-DD                                           | <ul><li>Missing required params:  start_date</li> <li>Invalid start date: 2020/25/01</li></ul>                  
| hire_type         |          | String
| employee_type     |          | String | Accepted values: Intern, Regular                             | <ul><li>Missing required params:  last_name</li></ul>
| candidate_status  |          | String | Accepted values: offer_accepted, pre_offer                   | <ul><li>Missing required params:  candidate_status</li></ul>
| legal_entity      |          | String | 
| cost_center_id    |          | String |                                                              | <ul><li>Missing required params: cost_center_id</li></ul>
| blocked           |          | Boolean| Disable a user account in Xpand.                             | <ul><li>Blocked can only be true or false</li></ul>
| reason_blocked    |          | String | A brief description of why the user why the user account is being disabled in Xpand
| external_ids      | required | JSON   | JSON where key is name of external service, e.g. `{"workday": "123456", "insight": "123456"}`. Only "workday" and "insight" are allowd keys. (For workday, Employee ID is used)| <ul><li>Missing required params:  {"external_ids"=>"insight"}</li><li>Invalid external ids:  bad_id_key</li></ul>
| office_location_id| required | JSON   | JSON where key is name of external service, e.g. `{"workday": "CHICAGO", "oracle": "New_York" (There must be an office location in Xpand with a matching employee id) | <ul><li>Missing required params:  office_location_id, Office location not found with ID: {"workday"=>"54321"}</li> <li>Office location not found for: {:office_location_id=>\"111\"}</li></ul>
| recruiter_ids     | required | JSON   | JSON where key is name of external service, e.g. `{"workday": "123456", "oracle": "123456", "success_factors": "123456"}` (There must be a recruter in Xpand or Workday with a matching employee id) | <ul><li>Missing required params:  recruiter</li> <li>Missing required params: recruiting_coordinator</li> <li>Recruiter not found with ID: {:recruiter=>{"workday"=>"12345"}}</li></ul>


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
curl -v -X POST https://domain-staging.xpand.io/api/v1/users -H "Content-Type: application/json" -H 'Accept: application/json' -H "Authorization: Token Ddfd33HGTTFFFww33FF" -d '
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
