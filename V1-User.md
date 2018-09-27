## User Search API

| Request | |
| ------------- | ------------- |
| URL  | /v1/user|
| Method  | POST |
| Header | Accept : application/json <br> Content-Type : application/json <br> Authorization : ynHzBeEiNP9wcksUi2KH |

Body 1
```
{
    "user" : {
        "email" : "test4@test.com" 
    }
}
```
Body 1
```
{
    "user" : {
        "name" : "test4" 
    }
}
```

-------------------------------------------------------------


| Response | |
| ------------- | ------------- |
| Status  | 200 OK |
| description | Complete |

``` 
{
    "user": {
        "id": 4,
        "name": "test4",
        "email": "test4@test.com",
        "phone": "01099999999",
        "birth": 808704000
    }
}
```
| Response | |
| ------------- | ------------- |
| Status  | 404 Not Found |
| description | Not Found Error |
```
{
    "message": {
        "code": 404,
        "message": [
            "Not found user."
        ]
    }
}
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