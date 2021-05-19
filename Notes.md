## Account & Security

### Register

_Url_: **POST** /register

_Request_:
```
{
 "username": "abc@xyz.com",
 "name": "ABC xyz",
 "phone": "9876543210", // 10-digits
 "password": "#######"
}
```

### Activate account
_Url_: **POST** /activate-account

_Request_:
```
{
 "username": "abc@xyz.com",
 "token": "adasd12312" // how to create this
}
```

### Login

Url: **POST** /login

_Request_:
```
{
 "username": "ABC",
 "password": "###"
}
```
_Response_: `adlasndal131l3dmasdnaandadasuda1312basjdbaasda`

### User Profile
_Url_: **GET** /user-profile
_Request_:
```
{
 "username": "",
 "access-token": ""
}
```
_Response_:
```
{
 "username": "",
 "name": "",
 "phone": ""
}
```

### Reset password
Url: **POST** /reset-password

_Request_:
```
{
  "username": "abc@xyz.com"
}
```

## Reviews

### Create review (admin)
Url: **PUT** /user-review

_Request_:
```
{
 "reviewType": "facebook", // facebook/instagram/medium
 "thumbnail": "admal1231madmlasda", // binary
 "date": "2021-0-01",
 "url": "http://fb.com....",
 "title" : "Amazing facilities",
 "author": "John Doe"
}
```

### Get reviews
Url: **GET** /user-reviews/reviewType=facebook

_Request_:
{
 "reviewId": "123",
 "reviewType": "facebook",
 "thumbnail": "admal1231madmlasda", // binary
 "date": "2021-0-01",
 "url": "http://fb.com....",
 "title" : "Amazing facilities",
 "author": "John Doe"
}
```

### Edit review
Url: **POST** /user-review/123

_Request_:
```
{
 "thumbnail": "admal1231madmlasda", // binary
 "date": "2021-0-01",
 "url": "http://fb.com....",
 "title" : "Amazing facilities",
 "author": "John Doe"
}
```

### Delete review
Url: **DELETE** /user-review/123


## Bookings

### Create booking
