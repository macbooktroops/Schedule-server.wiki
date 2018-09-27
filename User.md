1. [SignUp](https://github.com/macbooktroops/Schedule-server/wiki/User#SingUp)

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

2. [SignIn](https://github.com/macbooktroops/Schedule-server/wiki/User#SignIn)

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