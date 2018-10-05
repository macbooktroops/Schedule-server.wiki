## 1. Friends Search API

| Request | |
| ------------- | ------------- |
| URL  | /v1/friends |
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
        "id": 4,
        "name": "test4",
        "email": "test4@test.com",
        "birth": 808704000
    },
    {
        "id": 5,
        "name": "test5",
        "email": "test5@test.com",
        "birth": 808704000
    }
]
```
| Response | |
| ------------- | ------------- |
| Status  | 200 OK |
| description | Complete |
```
[]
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

## 2. New Friend API

| Request | |
| ------------- | ------------- |
| URL  | /v1/friends/new |
| Method  | POST |
| Header | Accept : application/json <br> Content-Type : application/json <br> Authorization : ynHzBeEiNP9wcksUi2KH |

Body
```
[ 2, 3, 4 ]
```

-------------------------------------------------------------

| Response | |
| ------------- | ------------- |
| Status  | 200 OK |
| description | Complete |

``` 
[
    {
        "id": 2,
        "name": "test2",
        "email": "test2@test.com",
        "birth": 808704000
    },
    {
        "id": 3,
        "name": "test3",
        "email": "test3@test.com",
        "birth": 808704000
    }
]
```

| Response | |
| ------------- | ------------- |
| Status  | 200 OK |
| description | Complete |

``` 
[]
```

| Response | |
| ------------- | ------------- |
| Status  | 400 Bad Request |
| description | No have users id |
```
{
    "code": 400,
    "message": [
        "No have users id"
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

## 3. Friends Assent API

| Request | |
| ------------- | ------------- |
| URL  | /v1/friends/4/consent |
| Method  | GET |
| Header | Accept : application/json <br> Content-Type : application/json <br> Authorization : ynHzBeEiNP9wcksUi2KH |
| Paramter | 4 |

-------------------------------------------------------------

| Response | |
| ------------- | ------------- |
| Status  | 200 OK |
| description | Complete |

``` 
{
    "answer": false,
    "answered_at": "2018-09-30 13:00:00"
}
```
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
| description | Not found friend |
```
{
    "code": 401,
    "message": [
        "Not Found Friend."
    ]
}
```
