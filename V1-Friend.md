## Friends Search API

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
    "message": {
        "code": 401,
        "message": [
            "Unauthorized auth_token."
        ]
    }
}
```