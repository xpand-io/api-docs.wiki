### Notes

**Offer Status**

The offer status will always be one of these values:

| Value              | Meaning
| -----              | -------
| `pending_approval` | Waiting to be approved by admins
| `approved`         | Approved and waiting to be sent by an admin
| `admin_rejected`   | Rejected by an admin before being sent
| `pending`          | Pending the candidate's decision
| `accepted`         | Accepted by the candidate
| `declined`         | Declined by the candidate
| `rescinded`        | Rescinded after being sent


**Get Offer Status**

### GET /api/v1/offer_letters/statuses/

Returns the status of the offer letters

**Sample request**
```
{
    "data": {
        "attributes": {
            "offer_id": ["1001", "1002"]
            }
       }
}
```
**Sample response**
```
{
  "data": {
    "attributes": [
    {
      "offer_id": "1001",
      "status": "accepted",
      "decision_date": "2012-03-20",
      "reason_type": "",
      "comments": ""
    },
    {
      "offer_id": "1002",
      "status": "pending",
      "decision_date": "2012-03-20",
      "reason_type": "",
      "comments": ""
    }
  }
}
```

**Sample cURL request**

`curl -i -H "Authorization: Token YOUR_API_KEY" -H "Content-Type: application/json" -X GET "https://subdomain.xpand.io/api/v1/offer_letters/status/123"`

### GET /api/v1/users/:id/offer_letters

Get offers for a user

**Sample response**
```
{
  "data": [
    {
      "id": "56d0d9807661670f29080000",
      "type": "offer_letters",
      "attributes": {
        "status": "pending",
        "job_title": "Steamboat Captain",
        "base_salary": "45000",
        "currency": "USD",
        "relocation": false
      },
      "relationships": {
        "user": {
          "data": {
            "id": "571a69f669702d445f000000",
            "type": "users"
          }
        }
      }
    }, {
      "id": "56d0d9807661670f29080001",
      "type": "offer_letters",
      "attributes": {
        "job_title": "Rodeo Clown",
        "base_salary": "45000",
        "currency": "USD",
        "relocation: true
      },
      "relationships": {
        "user": {
          "data": {
            "id": "571a69f669702d445f000000",
            "type": "users"
          }
        },
        "hiring_manager": {
          "data": {
            "id": "573fb8527427907084000047",
            "external_ids": { "workday": "123" },
            "type": "users"
          }
        }
      }
    }  
  ]
}
```

***

### GET /api/v1/offer_letters/:id(s)

Get details for one or more offers

To retrieve multiple offers, pass ids as comma separated list, for example:

`GET /offer_letters/56d0d9807661670f29080000,56fad16469702d63ce000000`

**Sample response (single)**
```
{
  "data": {
    "id": "56d0d9807661670f29080000",
    "type": "offer_letters",
    "attributes": {
      "job_title": "Steamboat Captain",
      "base_salary": "45000",
      "currency": "USD"
    },
      "relationships": {
        "user": {
          "data": {
            "id": "571a69f669702d445f000000",
            "type": "users"
          }
        }
      }
  }
}
```

**Sample response (multiple)**
```
{
  "data": [
    {
      "id": "56d0d9807661670f29080000",
      "type": "offer_letters",
      "attributes": {
        "job_title": "Steamboat Captain",
        "base_salary": "45000",
        "currency": "USD",
        "relocation": false
      },
      "relationships": {
        "user": {
          "data": {
            "id": "571a69f669702d445f000000",
            "type": "users"
          }
        }
      }
    }, {
      "id": "56d0d9807661670f29080001",
      "type": "offer_letters",
      "attributes": {
        "job_title": "Rodeo Clown",
        "base_salary": "45000",
        "currency": "USD",
        "relocation: true
      },
      "relationships": {
        "user": {
          "data": {
            "id": "571a69f669702d445f000000",
            "type": "users"
          }
        }
      }
    }  
  ]
}
```

***

### POST /api/v1/users/:id/offer_letters

Assign an offer to a user

**Parameters for offer object**

| Name                      | Required | Default | Notes |
| ----                      |   :--:   | ------- | ----- |
| job_title                 | required
| currency                  | required |         | ISO 4217 currency code (USD, CNY, etc)
| base_salary               | required |         | integer 
| target_salary             |          |         | integer
| max_salary                |          |         | integer
| rsu                       |          |         | integer
| annual_bonus_percent      |          |         | integer
| signing_bonus_amount      |          |         | integer
| commission_amount         |          |         | integer
| car_allowance             |          |         | integer
| relocation                |          | false   | true or false
| relocation_flex_allowance |          |         | integer
| work_from_home            |          | false   | true or false
| immigration               |          | false   | true or false
| visa_sponsorship_notes
| start_date                |          |         | format: YYYY-MM-DD
| end_date                  |          |         | format: YYYY-MM-DD
| induction_date            |          |         | format: YYYY-MM-DD
| induction_location_id     |          |         | `{ "external_key" : "[EXTERNAL ID]" }`
| urgent                    |          | false
| notes                     |          | 
| expiration_date           |          |         | format: YYYY-MM-DD
| hiring_manager_email
| recruiter_email
| office_location_id        |          |         | `{ "external_key" : "[EXTERNAL ID]" }`
| hire_type
| is_exempt                 |          |         | true or false
| is_temp_conversion        |          |         | true or false
| application_id
| requisition_id
| candidate_id
| cost_center_id
| time_type                 |          | Full Time | "Full Time" or "Part Time"
| employee_type
| job_code
| job_level

**Notes**
* An offer can only be created if there is a letter template available for the user. If none can be found, an error will be returned
* The new offer will have a status of `pending_approval`

***

### PATCH /api/v1/offer_letters/:id

Update an offer

**Parameters for offer object**

Parameters are same as for creating an offer (`POST /user/:id/offer_letters`) with one addition

| Name                      | Required | Default | Notes |
| ----                      |   :--:   | ------- | ----- |
| status                    |          |         | pending, pending_approval, accepted, declined, admin_rejected |


**Notes**
* Attempting to set an offer to `pending` status will return an error if the user already has an offer with the `pending` status.

***

### DELETE /api/v1/offer_letters/:id

Invalidate an offer

**Notes** 
* This does not delete the offer, but marks it as rejected. It will still show up in requests for `GET /user/:id/offer_letters`
