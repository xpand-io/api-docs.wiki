### GET /api/v1/users

Get details for a multiple users.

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
          "ATS_ID": "123",
          "HRIS_ID": "abc"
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

Get details for a single user. The id can be an Xpand ID, or an external ID in the format `external_service=external_id`, for example `GET /api/v1/users/HRIS_ID=123456`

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
        "ATS_ID": "123",
        "HRIS_ID": "abc"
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

| Name              | Required | Type   | Notes   | Validation messages
| ----              |   :--:   | -----  | -----   | -----
| email             | required | String | Must be a valid email address. Must be unique for each user. Non case-sensitive. <br> Regex validation: ^(?!.*\.\.)[a-zA-Z0-9][\w\-.]*@[A-Za-z\d\-]+(\.[A-Za-z\d\-]+)*\.[A-Za-z]+$ | <ul><li>Missing required params:  email</li> <li>Email address already exists</li> <li>Email address invalid: joe@example</li></ul>
| work_email        |          | String | Must be a valid email address. Must be unique for each user. | <ul><li>Email address already exists</li> <li>Email address invalid: joe@work-example</li></ul>
| first_name        | required | String | Must not contain numbers or any of the following special characters !@#$%^&*() | <ul><li>Missing required params:  first_name</li> <li>First name has invalid characters</li></ul>
| middle_name       |          | String | Must not contain numbers or any of the following special characters !@#$%^&*() | <ul><li>Middle name has invalid characters</li></ul>
| last_name         | required | String | Must not contain numbers or any of the following special characters !@#$%^&*() | <ul><li>Missing required params:  last_name</li> <li>Last name has invalid characters</li></ul>
| start_date        | required | String | Format: YYYY-MM-DD. Can be present, or future dates only.   | <ul><li>Missing required params:  start_date</li> <li>Invalid start date: 2020/25/01</li><li>Start date cannot be a past date</li></ul>                  
| employee_type     | required for offer_accepted and offer_extended candidates | String | See reference values [here](https://github.com/xpand-io/api-docs/wiki/Reference-Data) for allowed employee type values.                            | <ul><li>Missing required params:  employee_type</li></ul>
| candidate_status  | | String | See reference values [here](https://github.com/xpand-io/api-docs/wiki/Reference-Data) for allowed candidate status values. | <ul><li>Missing required params:  candidate_status</li></ul>
| legal_entity      |          | String | See reference values [here](https://github.com/xpand-io/api-docs/wiki/Reference-Data) for existing legal entity values.
| blocked           |          | Boolean| Disable or enable a user account in Xpand.                             | <ul><li>Blocked can only be true or false</li></ul>
| reason_blocked    |          | String | A brief description of why the user why the user account is being disabled in Xpand
| ats_id        | required | String | This is the unique id of the Applicant Tracking System (ATS) | <ul><li>Missing required params:  ats_id</li></ul>
| hris_id        | | String | This is the employee id of the Human Resource Information Systems (HRIS) | <ul><li>Missing required params:  hris_id</li></ul>
| office_location_id| required | JSON   | JSON where key is name of external service, e.g. `{"HRIS_ID": "NEWYORK". There must be an office location in Xpand with a matching employee id. See reference values [here](https://github.com/xpand-io/api-docs/wiki/Reference-Data) for existing office location external ids | <ul><li>Missing required params:  office_location_id, Office location not found with ID: {"HRIS_ID"=>"54321"}</li> <li>Office location not found for: {:office_location_id=>\"111\"}</li></ul>
| recruiter_ids     | | JSON   | JSON where key is name of external service, e.g. `{:recruiter=>{"HRIS_SYS"=>"12345"}, recruiting_manager=>{"HRIS_SYS"=>"56789"}}` (There must be a recruiter in Xpand or HRIS_SYS(Ex: workday) with a matching employee id) | <ul><li>Missing required params:  recruiter</li> <li>Missing required params: recruiting_coordinator</li> <li>Recruiter not found with ID: {:recruiter=>{"HRIS_SYS"=>"12345"}}</li></ul>
| manager_ids     | optional | JSON   | JSON where key is name of external service, e.g. `{"HRIS_SYS": ["123456", "45678"]}` (There must be a manager in Xpand or HRIS with a matching employee id) | <ul><li>Manager not found with ID: #{HRIS_ID}</li></ul>
| offer_extended_date   |required for offer_extended candidates | String| Format: YYYY-MM-DD. Can be past dates only.                             | <ul><li>Missing required params:  offer_extended_date</li> <li>Invalid offer extended date: 2020/25/01</li><li>offer extended date cannot be in future date</li></ul>
| offer_decision_date   |required for offer_rejected or offer_accepted candidates | String| Format: YYYY-MM-DD. Can be past dates only.                             | <ul><li>Missing required params:  offer_extended_date</li> <li>Invalid offer extended date: 2020/25/01</li><li>offer extended date cannot be in future date</li></ul>
| documents      | | Array  | Array which holds the collection of document information, e.g. <ul><li>document_type (String)(Ex: offer_letter,resume,ssn,others)</li><li>document_number (String)</li><li></li>document_title (String)</li><li>document_description (String)</li><li>issuer (String)</li><li>issuer_city (String)</li><li>issuer_state (String)</li><li>issuer_country (String)</li><li>issued_date (String)</li><li>expiry_date (String)</li><li>files (Array) [{file_name:'', file_content_base64:''}]</li></ul>| <ul><li>Missing required params: document_type</li><li>Invalid issue date: 2020/25/01</li><li>Expiry date cannot be a past date</li><li>Invalid document_type: Doc</li></ul>
| position_data      | | JSON  | JSON which holds job information, e.g. <ul></ul><li>job_family (String)</li><li>business_unit (String)</li><li>department (String)</li><li>position_type (String)</li><li>pay_rate (String)</li><li>division (String)</li><li>job_title (String)</li><li>weekly_work_hours (String)</li></ul><li>job_level (String) See reference values [here](https://github.com/xpand-io/api-docs/wiki/Reference-Data)</li><li>cost_center_id (String) See reference values [here](https://github.com/xpand-io/api-docs/wiki/Reference-Data)</li>| <ul><li>Missing required params: job_title, division, job_family</li><li>Job Family not found for: {:job_family=>"JOB123"}</li></ul>
| offer_data      | | JSON  | JSON which holds offer information, e.g. <ul></ul><li>job_application_id (String)</li><li>offer_id (String)</li><li>offer_dispositioned (String)</li><li>campus (String)</li><li>compensation (String)</li><li>compensation_currency (String)</li><li>non_compete_duration (String)</li><li>supplemental_non_compete_duration (String)</li><li>flsa_status (String)</li><li>respond_by_date (String)Format: YYYY-MM-DD</li><li>attorney_only (String)</li><li>confidential (String)</li><li>regulated (String)</li><li>regulated_status (String)</li><li>smcr</li>| <ul><li>Missing required params: job_application_id, offer_id</li></ul>
| educations    | | Array  | Array which holds the collection of education information, e.g. <ul><li>school_name (String)</li><li>degree (String)</li><li></li>start_date (String)</li><li>end_date (String)</li><li>student_id (String)</li><li>time_type (String)</li><li>specialization (String)</li><li>graduation_date (String)</li><li>grade (String)</li><li>address (JSON){street:'', city:'', state:'', postal_code:'', country:''}</li><li>files (Array)[{file_name:'', file_content_base64:''}]</li></ul>| <ul><li>Missing required params: school_name, student_id, degree</li><li>Invalid start date: 2020/25/01</li><li>End date cannot be a prior to start date</li></ul>
| work_experiences| | Array  | Array which holds the collection of employment information, e.g. <ul><li>employer (String)</li><li>employee_id (String)</li><li></li>start_date (String)</li><li>end_date (String)</li><li>current (Boolean)</li><li>job_title (String)</li><li>department (String)</li><li>employment_type (String)</li><li>reason_for_leaving (String)</li><li>manager_name (String)</li><li>manager_phone (String)</li><li>manager_email (String)</li><li>hr_name (String)</li><li>hr_phone (String)</li><li>hr_email (String)</li><li>address (JSON){street:'', city:'', state:'', postal_code:'', country:''}</li><li>files (Array)[{file_name:'', file_content_base64:''}]</li></ul>| <ul><li>Missing required params: employer, employee_id</li><li>Invalid start date: 2020/25/01</li><li>End date cannot be a prior to start date</li></ul>
| addresses| | Array  | Array which holds the collection of address information, e.g. <ul><li>line_1 (String)</li><li>line_2 (String)</li><li>line_3 (String)</li><li>city (String)</li><li>state (String)</li><li>postal_code (String)</li><li>country (String)</li><li>current (Boolean)</li><li>permanent (Boolean)</li><li>start_date (String)</li><li>end_date (String)</li><li>files (Array)[{file_name:'', file_content_base64:''}]</li></ul>| <ul><li>Missing required params: line1, city, state, country</li><li>Invalid start date: 2020/25/01</li><li>End date cannot be a prior to start date</li></ul>
| phone_numbers| | Array  | Array which holds the collection of phone information, e.g. <ul><li>number (String)(E.164 Format)</li><li>type (String)(Ex: mobile,landline,unknown)</li><li>primary (Boolean)</li></ul>| <ul><li>Missing required params: number, type, primary</li></ul>



**Sample Input Offer Accepted**
```
{
    "data": {
        "attributes": {
            "external_ids": {
                "ATS_ID": "test123",
                "HRIS_ID": null
            },
            "candidate_status": "offer_accepted",
            "first_name": "Joe",
            "last_name": "User",
            "email": "test123@xpand.io",
            "start_date": "2020-09-08",
            "legal_entity": "LE1",
            "cost_center_id": "CC1",
            "employee_type": "Intern",
            "blocked": false,
            "relocation_type": "none",
            "office_location_id": {
                "HRIS_ID": "NEWYORK"
            },
            "recruiter_ids": {
                "recruiter": {
                    "HRIS_SYS": "45678"
                },
                "recruiting_coordinator": {
                    "HRIS_SYS":"87654"
                },
                "recruiting_manager": {
                    "HRIS_SYS":"87654"
                }
            },
            "manager_ids": {
                "HRIS_ID": ["45678", "45678"]
            },
            "educations": [
               {
                 "school_name": "string", /* College/ Institute/ University, Location */
                 "degree": "string", /* Course Name / Qualification/ Program Type */
                 "start_date": "string", /* Year Started */
                 "end_date": "string", /* Year of Passing */
                 "student_id": "string", /* Roll No/ Registration No/Enrollment No. */
                 "time_type": "string", /* Mode of Qualification/(Full Time/Part Time) */
                 "specialization": "string", /* Specialization */
                 "graduation_date": "string", /* Graduation Date */
                 "grade": "string", /* Grade */
                 "address": {
                    "street": "string",
                    "city": "string",
                    "state": "string",
                    "postal_code": "string",
                    "country": "string"
                 },
                 "files": [
                    {
                      "file_name": "string", /* File Name. */
                      "file_content_base64": "string" /* Base 64 encoded string representation of the electronic file. */
                    }
                 ]
               }
            ],
            "work_experiences": [
                 {
                   "employer": "string", /* Company Name */
                   "employee_id": "string", /* Employee Code */
                   "start_date": "string", /* Year Started */
                   "end_date": "string", /* Year of Ended */
                   "current": "string", /* Current Employer */
                   "job_title": "string", /* Designation */
                   "department": "string", /* Department */
                   "employment_type": "string", /* Employment Type Regular/Contractor */
                   "reason_for_leaving": "string", /* Reason for Leaving */
                   "manager_name": "string", /* Manager Name */
                   "manager_phone": "string", /* Manager Phone */
                   "manager_email": "string", /* Manager Email */
                   "hr_name": "string", /* HR Name */
                   "hr_phone": "string", /* HR Phone */
                   "hr_email": "string", /* HR Email */
                   "address": {
                     "street": "string",
                     "city": "string",
                     "state": "string",
                     "postal_code": "string",
                     "country": "string"
                   },
                   "files": [
                    {
                      "file_name": "string", /* File Name. */
                      "file_content_base64": "string" /* Base 64 encoded string representation of the electronic file. */
                    }
                   ]
                 }
             ],
            "documents": [
                {
                    "document_type": "string", /* Type of document for the case eg. Passport, Driving Licence. Visa */
                    "document_number": "string", /* Identification number for the document eg. Passport number for a Passport. */
                    "document_title": "string", /* Title of the document. */
                    "document_description": "string", /* Description of the document. */
                    "issuer": "string", /* Issuing authority for the document. */
                    "issuer_city": "string", /* City which is the issuing authority of the document. */
                    "issuer_state": "string", /* State or Province which is the issuing authority of the document. */
                    "issuer_country": "string", /* Country which is the issuing authority of the document. */
                    "issued_date": "string", /* Date on which the document was issued. */
                    "expiry_date": "string", /* Expiry date of the document. */
                    "files": [
                        {
                            "file_name": "string", /* File Name. */
                            "file_content_base64": "string" /* Base 64 encoded string representation of the electronic file. */
                        }
                    ]
                }
            ],
            "addresses": [
              {
                "line_1": "31 St, 34 West",
                "line_2": "",
                "line_3": "",
                "city": "New York",
                "state": "New York",
                "postal_code": "10018",
                "country": "USA",
                "current": "true",
                "permanent": "false",
                "start_date": "2020-09-08",
                "end_date": "2023-09-08",
                "files": [
                 {
                   "file_name": "string", /* File Name. */
                   "file_content_base64": "string" /* Base 64 encoded string representation of the electronic file. */
                  }
                 ]
                }
            ],
           "phone_numbers": [
            {
               "number": "+14044580880",
               "type": "mobile",
               "primary": "true"
             },
             {
                "number": "+18559716364",
                "type": "landline",
                "primary": "false"
              }
            ],
            "position_data": {
              "job_family": "",
              "business_unit": "",
              "department": "",
              "position_type": "",
              "pay_rate": "",
              "division": "",
              "job_title": "",
              "weekly_work_hours": "",
              "job_level": "",
              "cost_center_id": ""
             },
            "offer_data": {
               "job_application_id": "",
               "offer_id": "",
               "offer_dispositioned": "",
               "campus": "",
               "compensation": "",
               "compensation_currency": "",
               "non_compete_duration": "",
               "supplemental_non_compete_duration": "",
               "flsa_status": "",
               "respond_by_date": "",
               "attorney_only": "",
               "confidential": "",
               "regulated": "",
               "regulated_status": ""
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
      "recruiter": {"HRIS_SYS": "012599"}, 
      "recruiting_coordinator": {"HRIS_SYS": "018004"}
      "recruiting_manager": {"HRIS_SYS": "018004"}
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
        "recruiting_coordinator": {"workday": "0946"},
        "recruiting_manager": {"workday": "0946"}
      },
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
        "recruiting_coordinator": {"workday": "0946"},
        "recruiting_manager": {"workday": "0946"}
      },
      "job_level": "S1"
    }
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
