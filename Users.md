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

Get details for a single user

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

| Name       | Required | Notes |
| ----       |   :--:   | ----- |
| first_name | optional ||
| last_name  | optional ||
| email      | optional ||
| start_date | optional | format: YYYY-MM-DD |

**Sample Input**
```
{
  "data": {
    "attributes": {
      "first_name": "Updated Joe",
      "last_name": "Updated User",
    }
  }
}
```

**Sample response**
```
{
  "data": {
    "id": "56d0d9807661670f29080000",
    "type": "users",
    "attributes": {
      "first_name": "Updated Joe",
      "last_name": "Updated User",
      "email": "joe.user@domain.com",
      "start_date": "2012-03-20"
    }
  }
}
```

**Sample cURL request**

`curl -i -H "Authorization: Token YOUR_API_KEY" -H "Content-Type: application/json" -X PATCH -d '{"data": {"attributes": {"first_name": "Updated Joe", "last_name": "Updated User"}}}' "https://subdomain.xpand.io/api/v1/users/56d0b74f69702d62f4000000"`
