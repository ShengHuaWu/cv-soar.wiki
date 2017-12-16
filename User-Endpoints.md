### Get user info

method: `GET`

path: `/users/:id`

success response example:
```
{
    "user": {
        "last_name": "Wu",
        "email": "shenghua.wu@hotmail.com",
        "id": "1",
        "first_name": "ShengHua",
        "token": "0987654321",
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