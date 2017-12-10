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

### Experiences

### Educations

### Skills