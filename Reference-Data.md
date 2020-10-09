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

##  Job Profiles

### GET /api/v1/users/job_profiles
Get details of all the Job Profiles

**Sample requests**

`GET /api/v1/users/job_profiles`

**Sample response**
```
{
  "data": [
    {
      "id": "5ee196359211cd2d735f28c9",
      "type": "workday_job_profiles",
      "attributes": {
        "created_at": "2020-06-11T02:25:57Z",
	      "updated_at": "2020-06-11T02:25:57Z",
	      "name": "Macro Strategies-Business Leader-L8",
	      "reference_id": "10802",
	      "job_family_id": "Business Leader",
	      "job_family_group_id": "134bed8c92aa01c018c0902dbc28159b",
	      "career_track_level": "L8"
      }
    }
  ]
}
```

**Sample cURL request**

`curl -i -H "Authorization: Token YOUR_API_KEY" -H "Content-Type: application/json" -X GET "https://subdomain.xpand.io/api/v1/users/job_profiles"`

##  Employee Types

### GET /api/v1/users/employee_types
Get details of all the Employee Types

**Sample requests**

`GET /api/v1/users/employee_types`

**Sample response**
```
{
  "data": [
    {
      "id": "5f7b89e824a5b6310e50ab78",
      "type": "list_of_values_options",
      "attributes": {
        "name": "Intern (Fixed Term) (Trainee)",
        "value": "Intern"
      }
    }
  ]
}
```

**Sample cURL request**

`curl -i -H "Authorization: Token YOUR_API_KEY" -H "Content-Type: application/json" -X GET "https://subdomain.xpand.io/api/v1/users/employee_types"`

##  Cost Centers

### GET /api/v1/users/cost_centers
Get details of all the Cost Centers

**Sample requests**

`GET /api/v1/users/cost_centers`

**Sample response**
```
{
  "data": [
    {
      "id": "5f7b89de24a5b6310e50a7cd",
      "type": "list_of_values_options",
      "attributes": {
        "name": "Bridgefield Winddown",
        "value": "7R000"
      }
    }
  ]
}
```

**Sample cURL request**

`curl -i -H "Authorization: Token YOUR_API_KEY" -H "Content-Type: application/json" -X GET "https://subdomain.xpand.io/api/v1/users/cost_centers"`

##  Legal Entities

### GET /api/v1/users/legal_entities
Get details of all the Legal Entities

**Sample requests**

`GET /api/v1/users/legal_entities`

**Sample response**
```
{
  "data": [
    {
      "id": "5f7b89de24a5b6310e50a7cd",
      "type": "list_of_values_options",
      "attributes": {
        "name": "Xpand Limited",
        "value": "XPL"
      }
    }
  ]
}
```

**Sample cURL request**

`curl -i -H "Authorization: Token YOUR_API_KEY" -H "Content-Type: application/json" -X GET "https://subdomain.xpand.io/api/v1/users/legal_entities"`

##  Candidate Statuses

### GET /api/v1/users/candidate_statuses
Get details of all the Candidate Statuses

**Sample requests**

`GET /api/v1/users/candidate_statuses`

**Sample response**
```
{
  "data": [
    {
      "id": "5f7b89de24a5b6310e50a7cd",
      "type": "list_of_values_options",
      "attributes": {
        "name": "Xpand Limited",
        "value": "XPL"
      }
    }
  ]
}
```

**Sample cURL request**

`curl -i -H "Authorization: Token YOUR_API_KEY" -H "Content-Type: application/json" -X GET "https://subdomain.xpand.io/api/v1/users/candidate_statuses"`

