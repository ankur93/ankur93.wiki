## 1. Account & Security

### 1.1 Register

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

### 1.2 Activate account
_Url_: **POST** /activate-account

_Request_:
```
{
 "username": "abc@xyz.com",
 "token": "adasd12312" // how to create this
}
```

### 1.3 Login

Url: **POST** /login

_Request_:
```
{
 "username": "abc@xyz.com",
 "password": "###"
}
```
_Response_: `adlasndal131l3dmasdnaandadasuda1312basjdbaasda`

### 1.4 User Profile
_Url_: **GET** /user-profile
_Request_:
```
{
 "username": "abc@xyz.com",
 "access-token": "adlasndal131l3dmasdnaandadasuda1312basjdbaasda"
}
```
_Response_:
```
{
 "username": "abc@xyz.com",
 "name": "ABC XYZ",
 "phone": "9876543210"
}
```

### 1.5 Reset password
_Url_: **POST** /reset-password

_Request_:
```
{
  "username": "abc@xyz.com"
}
```

## 2. Reviews
> Add image size limit

### 2.1 Create review (admin)
_Url_: **PUT** /user-review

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
_Response_:
```
{
 "reviewId": "123",
 "reviewType": "facebook",
 "thumbnail": "admal1231madmlasda", // binary
 "date": "2021-0-01",
 "url": "http://fb.com....",
 "title" : "Amazing facilities",
 "author": "John Doe"
}

### 2.2 Get reviews
_Url_: **GET** /user-reviews/reviewType=facebook

_Request_:
```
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

### 2.3 Edit review
_Url_: **POST** /user-review/123

_Request_:
```
{
 "reviewType": "facebook",
 "thumbnail": "admal1231madmlasda", // binary
 "date": "2021-0-01",
 "url": "http://fb.com....",
 "title" : "Amazing facilities",
 "author": "John Doe"
}
```
_Response_:
```
{
 "reviewId": "123",
 "reviewType": "facebook",
 "thumbnail": "admal1231madmlasda", // binary
 "date": "2021-0-01",
 "url": "http://fb.com....",
 "title" : "Amazing facilities",
 "author": "John Doe"
}

### 2.4 Delete review
Url: **DELETE** /user-review/123
_Response_: `HTTP Status 204`

## 3. Bookings

### 3.1 Get available slots

### 3.2 Create booking

### 3.3 Edit booking

### 3.4 Get booking

### 3.5 Delete booking
