## 1. Search Schedules API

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
        "state" : 0,
        "start_time": "2018-09-30 13:00:00",
        "latitude": 37.6237604,
        "longitude": 126.9218479,
        "user": [
            {
                "id": 2,
                "name": "test2",
                "email": "test2@test.com",
                "arrive": false
            },
            {
                 "id": 3,
                "name": "test3",
                "email": "test3@test.com",
                "arrive": false
            }
        ]
    },
    {
        "id": 2,
        "title": "오늘창업허브 ㅋㅋ",
        "state" : 0,
        "start_time": "2018-09-30 13:00:00"
        "latitude": 37.6237604,
        "longitude": 126.9218479,
        "user": [
            {
                "id": 2,
                "name": "test2",
                "email": "test2@test.com",
                "arrive": false
            },
            {
                 "id": 3,
                "name": "test3",
                "email": "test3@test.com",
                "arrive": false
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
        "state" : 0,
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
    "state" : 0,
    "start_time": "2018-10-01 13:00:00",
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

## 3. Detail Schedule API

| Request | |
| ------------- | ------------- |
| URL  | /v1/schedule/1 |
| Method  | GET |
| Header | Accept : application/json <br> Content-Type : application/json <br> Authorization : ynHzBeEiNP9wcksUi2KH |
| Paramter | 1 |

-------------------------------------------------------------

| Response | |
| ------------- | ------------- |
| Status  | 200 OK |
| description | Complete |

``` 
{
    "id": 1,
    "title": "오늘창업허브 ㅋㅋ",
    "state" : 0,
    "start_time": "2018-09-30 13:00:00",
    "latitude": 37.6237604,
    "longitude": 126.9218479,
    "user": [
        {
            "id": 5,
            "name": "test2",
            "email": "test2@test.com",
            "arrive": false
        },
        {
            "id": 6,
            "name": "test3",
            "email": "test3@test.com",
            "arrive": false
        },
        {
            "id": 1,
            "name": "test",
            "email": "test@test.com",
            "arrive": true
        }
    ]
}
```

| Response | |
| ------------- | ------------- |
| Status  | 406 Not Acceptable |
| description | html not support error |
```
{
    "code": 406,
    "message": [
        "Not Acceptable, not supports."
    ]
}
```

| Response | |
| ------------- | ------------- |
| Status  | 404 Not Found |
| description | Not found schedule |
```
{
    "code": 404,
    "message": [
       "Not found schedule."
    ]
}
```

## 4. Update Schedule API

| Request | |
| ------------- | ------------- |
| URL  | /v1/schedule/edit/1 |
| Method  | POST |
| Header | Accept : application/json <br> Content-Type : application/json <br> Authorization : ynHzBeEiNP9wcksUi2KH |
| Paramter | 1 |

Body
```
{
	"title": "오늘창업허브",
        "state" : 0,
	"start_time": "2018-10-01 13:00:00",
	"content": "내용입니다.",
	"latitude": 37.6237604,
	"longitude": 126.9218479
}
```

-------------------------------------------------------------

| Response | |
| ------------- | ------------- |
| Status  | 200 OK |
| description | Complete |

``` 
{
    "id": 1,
    "title": "오늘창업허브",
    "state" : 0,
    "start_time": "2018-10-01 13:00:00",
    "latitude": 37.6237604,
    "longitude": 126.9218479,
    "user": [
        {
            "id": 2,
            "name": "test2",
            "email": "test2@test.com",
            "arrive": true
        },
        {
            "id": 3,
            "name": "test3",
            "email": "test3@test.com",
            "arrive": true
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

| Response | |
| ------------- | ------------- |
| Status  | 403 Forbidden |
| description | not have permission |
```
{
    "code": 403,
    "message": [
       "Do not update."
    ]
}
```

| Response | |
| ------------- | ------------- |
| Status  | 404 Not Found |
| description | Not found schedule |
```
{
    "code": 404,
    "message": [
       "Not found schedule."
    ]
}
```

## 5. Delete Schedule API

| Request | |
| ------------- | ------------- |
| URL  | /v1/schedule/1 |
| Method  | DELETE |
| Header | Accept : application/json <br> Content-Type : application/json <br> Authorization : ynHzBeEiNP9wcksUi2KH |
| Paramter | 1 |

-------------------------------------------------------------

| Response | |
| ------------- | ------------- |
| Status  | 200 OK |
| description | Complete |

``` 
{
    "code": 200,
    "message": [
        "Delete Complete!"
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

| Response | |
| ------------- | ------------- |
| Status  | 403 Forbidden |
| description | not have permission |
```
{
    "code": 403,
    "message": [
       "Do not delete."
    ]
}
```

| Response | |
| ------------- | ------------- |
| Status  | 404 Not Found |
| description | Not found schedule |
```
{
    "code": 404,
    "message": [
       "Not found schedule."
    ]
}
```

## 6. Arrive Schedule API

| Request | |
| ------------- | ------------- |
| URL  | /v1/schedule/1/arrive |
| Method  | POST |
| Header | Accept : application/json <br> Content-Type : application/json <br> Authorization : ynHzBeEiNP9wcksUi2KH |
| Paramter | 1 |

-------------------------------------------------------------

| Response | |
| ------------- | ------------- |
| Status  | 200 OK |
| description | Complete |

``` 
{
    "code": 200,
    "message": [
        "Complete!"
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

| Response | |
| ------------- | ------------- |
| Status  | 404 Not Found |
| description | Not found schedule |
```
{
    "code": 404,
    "message": [
       "Not found schedule."
    ]
}
```

## 7. Assent Schedule API

| Request | |
| ------------- | ------------- |
| URL  | /v1/schedule/1/assent |
| Method  | POST |
| Header | Accept : application/json <br> Content-Type : application/json <br> Authorization : ynHzBeEiNP9wcksUi2KH |
| Paramter | 1 |
```
{
    "answer": true
}
```

-------------------------------------------------------------

| Response | |
| ------------- | ------------- |
| Status  | 200 OK |
| description | Complete |

``` 
{
    "code": 200,
    "message": [
        "Complete!"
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

| Response | |
| ------------- | ------------- |
| Status  | 404 Not Found |
| description | Not found schedule |
```
{
    "code": 404,
    "message": [
       "Not found schedule."
    ]
}
```