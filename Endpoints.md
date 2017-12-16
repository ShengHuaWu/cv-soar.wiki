## UnAuthenticated

<details>
<summary>Signup</summary>

method: `POST`

path: `/users/signup`

parameters:
```
last_name: String
first_name: String
email: String
password: String
```
* All of them are required.

parameters example:
```
{
    "last_name": "Wu",
    "first_name": "ShengHua",
    "email": "my_email@hotmail.com",
    "password": "my_password"
}
```

success response example:
```
{
    "user": {
        "id": 1,
        "last_name": "Wu",
        "first_name": "ShengHua",
        "email": "my_email@hotmail.com",
        "avatar": "",
        "token": "tgb456rfv829"
    }
}
```

</details>

<details>
<summary>Login</summary>

method: `POST`

path: `/users/login`

parameters:
```
email: String
password: String
```
* All of them are required.

parameters example:
```
{
    "email": "my_email@hotmail.com",
    "password": "my_password"
}
```

success response example:
```
{
    "user": {
        "id": 1,
        "last_name": "Wu",
        "first_name": "ShengHua",
        "email": "my_email@hotmail.com",
        "avatar": "",
        "token": "tgb456rfv829"
    }
}
```

</details>

## Authenticated

### Users

<details>
<summary>Get user info</summary>

method: `GET`

path: `/users/:id`

success response example:
```
{
    "user": {
        "last_name": "Wu",
        "email": "shenghua.wu@conichi.com",
        "id": "1",
        "first_name": "ShengHua",
        "token": "F6B87151-6F45-43DB-B9DC-8F14721E9427",
        "educations": [
            {
                "id": 1,
                "school": "NCTU",
                "description": "",
                "links": "",
                "user_id": 1,
                "start_date": "2011-09-01T00:00:00.000Z",
                "degree": "Master of Science",
                "end_date": "2012-06-01T00:00:00.000Z"
            }
        ],
        "avatar": "",
        "skills": [
            {
                "id": "1",
                "title": "Objective-C",
                "user_id": 1
            },
            {
                "id": "2",
                "title": "Swift",
                "user_id": 1
            }
        ],
        "experiences": [
            {
                "location": "Berlin, Germany",
                "id": "1",
                "description": "",
                "title": "iOS Developer",
                "links": "",
                "user_id": 1,
                "company": "Conichi",
                "start_date": "2017-09-17T00:00:00.000Z",
                "end_date": null
            }
        ]
    }
}
```

</detail>

### Experiences

### Educations

### Skills