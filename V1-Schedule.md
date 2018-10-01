## 1. Schedule Search API

| Request | |
| ------------- | ------------- |
| URL  | /v1/schedule?year=2018 |
| Method  | GET |
| Header | Accept : application/json <br> Content-Type : application/json <br> Authorization : ynHzBeEiNP9wcksUi2KH |

-------------------------------------------------------------

| Response | |
| ------------- | ------------- |
| Status  | 200 OK |
| description | Complete |

``` 
[
    {
        "id": 1,
        "title": "오늘창업허브 ㅋㅋ",
        "start_time": "2018-09-30 13:00:00",
        "latitude": 37.6237604,
        "longitude": 126.9218479,
        "user": [
            {
                "id": 2,
                "name": "test2",
                "email": "test2@test.com"
            },
            {
                 "id": 3,
                "name": "test3",
                "email": "test3@test.com"
            }
        ]
    },
    {
        "id": 2,
        "title": "오늘창업허브 ㅋㅋ",
        "start_time": "2018-09-30 13:00:00"
        "latitude": 37.6237604,
        "longitude": 126.9218479,
        "user": [
            {
                "id": 2,
                "name": "test2",
                "email": "test2@test.com"
            },
            {
                 "id": 3,
                "name": "test3",
                "email": "test3@test.com"
            }
        ]
    }
]
```

| Response | |
| ------------- | ------------- |
| Status  | 401 Unauthorized |
| description | Authorization token error |
```
{
    "code": 401,
    "message": [
        "Unauthorized auth_token."
    ]
}
```

## 2. New Schedule API

| Request | |
| ------------- | ------------- |
| URL  | /v1/schedule/new |
| Method  | POST |
| Header | Accept : application/json <br> Content-Type : application/json <br> Authorization : ynHzBeEiNP9wcksUi2KH |

Body
```
{
	"title": "오늘창업허브 ㅋㅋ",
	"start_time": "2018-09-30 13:00:00",
	"content": "adasdsadasdadsadasadasd",
	"latitude": 37.6237604,
	"longitude": 126.9218479,
        "user_ids" [ 2, 3 ]
}
```

-------------------------------------------------------------

| Response | |
| ------------- | ------------- |
| Status  | 200 OK |
| description | Complete |

``` 
{
    "id": 11,
    "title": "오늘창업허브 ㅋㅋ",
    "start_time": "2018-09-30T13:00:00.000Z",
    "latitude": 37.6237604,
    "longitude": 126.9218479,
    "user": [
        {
            "id": 2,
            "name": "test2",
            "email": "test2@test.com"
        },
        {
            "id": 3,
            "name": "test3",
            "email": "test3@test.com"
        }
    ]
}

```

| Response | |
| ------------- | ------------- |
| Status  | 401 Unauthorized |
| description | Authorization token error |
```
{
    "code": 401,
    "message": [
       "Unauthorized auth_token."
    ]
}
```