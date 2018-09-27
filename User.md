## 1. SignUp

| Request | |
| ------------- | ------------- |
| URL  | /users |
| Method  | POST |
| Header | Accept : application/json <br> Content-Type : application/json |
Body
```
{
    "user": {
	"name": "test5",
	"email": "test5@test.com",
	"password": "asd1234",
	"password_confirmation": "asd1234",
	"phone": "01030211717",
	"birth": "1995-08-18"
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
    "id": 7,
    "name": "test6",
    "email": "test6@test.com",
    "phone": "01030211717",
    "birth": "1995-08-18T00:00:00.000Z",
    "auth_token": null,
    "fcm_token": null,
    "created_at": "2018-09-27T12:05:23.847Z",
    "updated_at": "2018-09-27T12:05:23.847Z"
}
```

| Response | |
| ------------- | ------------- |
| Status  | 200 OK |
| description | Email alreay error |
```
{
    "message": {
        "code": 400,
        "message": [
            "Email has already been taken"
        ]
    }
}
```

| Response | |
| ------------- | ------------- |
| Status  | 200 OK |
| description | name alreay error |
```
{
    "message": {
	"code": 400,
	"message": [
	    "Name has already been taken"
	]
    }
}
```

| Response | |
| ------------- | ------------- |
| Status  | 406 OK |
| description | Header Accept is empty |
```
{
    "message": {
	"code": 406,
	"message": "Not Acceptable, not supports."
    }
}
```

## 2. SignIn

| Request | |
| ------------- | ------------- |
| URL  | /users/sign_in |
| Method  | POST |
| Header | Accept : application/json <br> Content-Type : application/json |
Body
```
{
    "user": {
	"email": "test5@test.com",
	"password": "asd1234",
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
    "id": 7,
    "name": "test6",
    "email": "test6@test.com",
    "phone": "01030211717",
    "birth": "1995-08-18T00:00:00.000Z",
    "auth_token": "-yxsPsKGpEkA8RrqUZg",
    "fcm_token": null,
    "created_at": "2018-09-27T12:05:23.847Z",
    "updated_at": "2018-09-27T12:05:23.847Z"
}
```

| Response | |
| ------------- | ------------- |
| Status  | 400 Bad Request |
| description | Email error |
```
{
    "message": {
        "code": 400,
        "message": [
            "The email is incorrect."
        ]
    }
}
```

| Response | |
| ------------- | ------------- |
| Status  | 400 Bad Request |
| description | password error |
```
{
    "message": {
	"code": 400,
	"message": [
	    "The password is incorrect."
	]
    }
}
```

## 3. Set FCM Token
| Request | |
| ------------- | ------------- |
| URL  | /v1/fcm_token |
| Method  | POST |
| Header | Accept : application/json <br> Content-Type : application/json <br> Authorization : ynHzBeEiNP9wcksUi2KH |
Body
```
{
    "user": {
        "fcm_token": "--V_YuJghX3WgiErPjDC"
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
    "message": {
        "code": 200,
        "message": [
            "Complete!"
        ]
    }
}
```

| Response | |
| ------------- | ------------- |
| Status  | 400 Bad Request |
| description | FCM Token is null |
```
{
    "message": {
        "code": 400,
        "message": [
            "fcm token is null."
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