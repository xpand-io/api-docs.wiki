### POST api/v1/background_check_reports/vendor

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
            "ATS_ID": "test123",
            "HRIS_ID": null
        },
        "badge_photo": null,
        "blocked": false,
        "reason_blocked": null,
        "candidate_status": "offer_accepted",
        "cost_center_id": "CC1",
        "job_profile_id": null,
        "relocation_type": "none",
        "legal_entity": "LE1",
        "recruiter_ids": {},
        "manager_id": {}
    }
  }
}
```

**Sample cURL request for Offer Accepted**

```
curl -v -X POST https://domain-staging.xpand.io/api/v1/users -H "Content-Type: application/json" -H 'Accept: application/json' -H "Authorization: Token YOUR_API_KEY" -d '
{
"data": {
  "attributes": {
    "external_ids": {
      "ATS_ID": "test123", 
      "HRIS_ID": nil
    }, 
    "candidate_status": "pre_offer", 
    "first_name": "Joe", 
    "last_name": "User", 
    "email": "test123@xpand.io", 
    "start_date": "2100-01-01", 
    "legal_entity": "LE1", 
    "recruiter_ids": {
      "recruiter": {"HRIS_ID": "012599"}, 
      "recruiting_coordinator": {"HRIS_ID": "018004"}
    }, 
    "manager_id": {"HRIS_ID": "012599"}, 
    "employee_type": "Regular", 
    "blocked": false}
  }
}'
```

**Sample Input Offer Rejected**
```
{
 "data": {
   "attributes": {
       "external_ids": {
         "ATS_ID": "test123",
         "HRIS_ID": null
       },
       "candidate_status": "offer_rejected",
       "offer_decision_date": "2022-04-05"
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
            "ATS_ID": "test123",
            "HRIS_ID": null
        },
        "badge_photo": null,
        "blocked": false,
        "reason_blocked": null,
        "candidate_status": "offer_accepted",
        "cost_center_id": "CC1",
        "job_profile_id": null,
        "relocation_type": "none",
        "legal_entity": "LE1",
        "recruiter_ids": {},
        "manager_id": {}
    }
  }
}
```

**Sample cURL request for Offer Rejected**


```
curl -v -X POST https://domain-staging.xpand.io/api/v1/users -H "Content-Type: application/json" -H 'Accept: application/json' -H "Authorization: Token YOUR_API_KEY" -d '
{
"data": {
  "attributes": {
    "external_ids": {
      "ATS_ID": "test123", 
      "HRIS_ID": nil
    }, 
    "candidate_status": "offer_rejected",
    "offer_decision_date": "2022-04-05"
    }
  }
}'
```

**Sample Input Offer Extended**
```
{
 "data": {
   "attributes": {
      "external_ids": {
         "insight": "ZA10001",
         "workday": ""
       },
      "candidate_status": "offer_extended",
      "start_date": "2022-04-30",
      "offer_extended_date": "2022-03-30",
      "first_name": "first_name",
      "last_name": "last_name",
      "email": "email@xpand.io",
      "recruiter_ids" : {
        "recruiter": {"workday": "0946"},
        "recruiting_coordinator": {"workday": "0946"}
      },
      "confidential": true,
      "job_level": "S1"
    }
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
            "ATS_ID": "test123",
            "HRIS_ID": null
        },
        "badge_photo": null,
        "blocked": false,
        "reason_blocked": null,
        "candidate_status": "offer_accepted",
        "cost_center_id": "CC1",
        "job_profile_id": null,
        "relocation_type": "none",
        "legal_entity": "LE1",
        "recruiter_ids": {},
        "manager_id": {}
    }
  }
}
```

**Sample cURL request for Offer Extended**


```
curl -v -X POST https://domain-staging.xpand.io/api/v1/users -H "Content-Type: application/json" -H 'Accept: application/json' -H "Authorization: Token YOUR_API_KEY" -d '
{
"data": {
  "attributes": {
      "external_ids": {
         "insight": "ZA10001",
         "workday": ""
       },
      "candidate_status": "offer_extended",
      "start_date": "2022-04-30",
      "offer_extended_date": "2022-03-30",
      "first_name": "first_name",
      "last_name": "last_name",
      "email": "email@xpand.io",
      "recruiter_ids" : {
        "recruiter": {"workday": "0946"},
        "recruiting_coordinator": {"workday": "0946"}
      },
      "confidential": true,
      "job_level": "S1"
    }
  }
}'
```