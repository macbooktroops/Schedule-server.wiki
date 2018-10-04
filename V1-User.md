## 1. User Search API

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
Body 2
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
        "birth": 808704000,
        "is_friend": false
    }
}
```
| Response | |
| ------------- | ------------- |
| Status  | 404 Not Found |
| description | Not Found Error |
```
{
    "code": 404,
    "message": [
        "Not found user."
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

## 2. Find User Email API

| Request | |
| ------------- | ------------- |
| URL  | /v1/user/email |
| Method  | POST |
| Header | Accept : application/json <br> Content-Type : application/json|

```
{
    "name": "test",
    "phone": "01030211717",
    "birth": "1995-08-18"
}
```

-------------------------------------------------------------


| Response | |
| ------------- | ------------- |
| Status  | 200 OK |
| description | Complete |

``` 
{
    "id": 5,
    "name": "test",
    "email": "test@test.com",
    "birth": 808704000
}
```
| Response | |
| ------------- | ------------- |
| Status  | 404 Not Found |
| description | Not Found Error |
```
{
    "code": 404,
    "message": [
        "Not found user."
    ]

}
```

## 3. Find User Password API

| Request | |
| ------------- | ------------- |
| URL  | /v1/user/password |
| Method  | POST |
| Header | Accept : application/json <br> Content-Type : application/json|

```
{
    "email": "test@test.com",
    "name": "test",
    "phone": "01030211717",
    "birth": "1995-08-18"
}
```

-------------------------------------------------------------


| Response | |
| ------------- | ------------- |
| Status  | 200 OK |
| description | Complete |

``` 
{
    "password_token": "xCs5LuWE7EzankT7biiu"
}
```
| Response | |
| ------------- | ------------- |
| Status  | 404 Not Found |
| description | Not Found Error |
```
{
    "code": 404,
    "message": [
        "Not found user."
    ]

}
```

## 4. Reset User Password API

| Request | |
| ------------- | ------------- |
| URL  | /v1/user/password/new |
| Method  | POST |
| Header | Accept : application/json <br> Content-Type : application/json <br> Authorization : sAdydXKCYko3myNjrfP4 |

```
{
    "user": {
	"password": "test1234",
	"password_confirmation": "test1234"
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
        "Unauthorized password_token."
    ]
}
```