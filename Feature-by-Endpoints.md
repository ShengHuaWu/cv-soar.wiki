## UnAuthenticated

### Signup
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

<details>
<summary>parameters example</summary>

```
{
    "last_name": "Wu",
    "first_name": "ShengHua",
    "email": "my_email@hotmail.com",
    "password": "my_password"
}
```

</details>

<details>
<summary>success response example</summary>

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

### Login
method: `POST`

path: `/users/login`

parameters:
```
email: String
password: String
```
* All of them are required.

<details>
<summary>parameters example</summary>

```
{
    "email": "my_email@hotmail.com",
    "password": "my_password"
}
```

</details>

<details>
<summary>success response example</summary>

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