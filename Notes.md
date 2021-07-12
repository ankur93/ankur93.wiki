## 1. Account & Security

### 1.1 Security Questions
_Url_: **GET** /secure-question

_Response_:
```
["Mother's maiden name", "Childhood friend"]
```

### 1.2 Register

_Url_: **POST** /register

_Request_:
```
{
 "username": "abc@xyz.com",
 "name": "ABC xyz",
 "phone": "9876543210", // 10-digits
 "secure_questions": [{"question": "answer"}, {"question": "answer"}]
}
```

### 1.3 Change password
_Url_: **POST** /change-password

_Request_:
```
{
 "username": "abc@xyz.com",
 "oldPwd": "#######",
 "newPwd": "#######"
}
```

_Response_: _200 OK_

### 1.4 Login

Url: **POST** /login

_Request_:
```
{
 "username": "abc@xyz.com",
 "password": "###"
}
```
_Response_: `adlasndal131l3dmasdnaandadasuda1312basjdbaasda`

### 1.5 User Profile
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
 "phone": "9876543210",
 "role": "ADM"
}
```

### 1.6 Reset password
_Url_: **POST** /reset-password

_Request_:
```
{
  "username": "abc@xyz.com"
}
```

### 1.7 Deactivate account

_Url_: **POST** /deactivate

_Request_:
```
{
  "username": "abc@xyz.com",
  "pwd": "#######",
  "access-token": "adlasndal131l3dmasdnaandadasuda1312basjdbaasda"
}
```

### 1.8 Delete account

_Url_: **POST** /delete-account

_Request_:
```
{
  "username": "abc@xyz.com",
  "pwd": "#######",
  "secure_questions": [{"question": "answer"}, {"question": "answer"}],
  "access-token": "adlasndal131l3dmasdnaandadasuda1312basjdbaasda"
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
 "author": "John Doe",
 "access-token": "adlasndal131l3dmasdnaandadasuda1312basjdbaasda"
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
```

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

### 2.3 Edit review(admin)
_Url_: **POST** /user-review/123

_Request_:
```
{
 "reviewType": "facebook",
 "thumbnail": "admal1231madmlasda", // binary
 "date": "2021-0-01",
 "url": "http://fb.com....",
 "title" : "Amazing facilities",
 "author": "John Doe",
 "access-token": "adlasndal131l3dmasdnaandadasuda1312basjdbaasda"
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
```

### 2.4 Delete review(admin)
Url: **DELETE** /user-review/123

_Request_:
```
{
 "access-token": "adlasndal131l3dmasdnaandadasuda1312basjdbaasda"
}
```

_Response_: `HTTP Status 204`

## 3. Bookings

### 3.1 Get available slots
_Url_: **GET** /available-meet-slots

_Request_:
```
{
 "access-token": "adlasndal131l3dmasdnaandadasuda1312basjdbaasda"
}
```

_Response_:
```
[
 {
   "date": "2021-07-01",
   "time": [ "0900", "1200", "1400", "1550" ]
 },
  {
   "date": "2021-07-02",
   "time": [ "0930", "1230", "1400", "1650" ]
  }
]
```

### 3.2 Add Slots(admin)
_Url_: **PUT** /meet-slot

_Request_:
```
{
 "date": "2021-07-31",
 "time": [ "1200", "1400" ],
 "access-token": "adlasndal131l3dmasdnaandadasuda1312basjdbaasda"
}
```
_Response_:
```
{
 "date": "2021-07-31",
 "time": [ "1200", "1400" ]
}
```

### 3.3 Remove Slots(admin)
_Url_: **POST** /meet-slot

_Request_:
```
{
 "date": "2021-07-31",
 "time": [ "1200", "1400" ],
 "access-token": "adlasndal131l3dmasdnaandadasuda1312basjdbaasda"
}
```
_Response_:
```
{
 "date": "",
 "time": [ "1200", "1400" ]
}
```

### 3.4 Create booking
_Url_: **PUT** /booking

_Request_:
```
{
 "username": "abc@xyz.com",
 "title": "Booking title",
 "description": "Booking description",
 "price": "20.99",
 "time": "2021-07-30 14:30:00",
 "access-token": "adlasndal131l3dmasdnaandadasuda1312basjdbaasda"
}
```
_Response_:
```
{
 "username": "abc@xyz.com",
 "bookingId": "223423423",
 "title": "Booking title",
 "description": "Booking description",
 "price": "20.99",
 "time": "2021-07-30 14:30:00",
 "createdOn": "2021-06-30 12:30:00"
}
```

### 3.5 Get all bookings (Admin)
_Url_: **GET** /all-booking

_Request_:
```
{
 "access-token": "adlasndal131l3dmasdnaandadasuda1312basjdbaasda"
}
```

_Response_:
```
[{
 "email": "abc@xyz.com",
 "username": "ABC XYZ",
 "phone": "9876543210",
 "bookingId": "223423423",
 "title": "Booking title",
 "description": "Booking description",
 "price": "20.99",
 "time": "2021-07-30 14:30:00",
 "createdOn": "2021-06-30 12:30:00"
}, ...]
```

### 3.6 Get booking (customer)

_Url_: **GET** /booking

_Request_:
```
{
 "access-token": "adlasndal131l3dmasdnaandadasuda1312basjdbaasda"
}
```

_Response_:
```
[{
 "bookingId": "223423423",
 "title": "Booking title",
 "description": "Booking description",
 "price": "20.99",
 "time": "2021-07-30 14:30:00",
 "createdOn": "2021-06-30 12:30:00"
}, ...]
```

### 3.7 Cancel booking
> Verify user owns the booking and compare bookings details in the request to the database before cancelling.

_Url_: **DLETE** /booking/{bookingId}

_Request_(Admin):
```
{
 "access-token": "adlasndal131l3dmasdnaandadasuda1312basjdbaasda"
}
```

_Request_(Customer):
```
{
 "access-token": "adlasndal131l3dmasdnaandadasuda1312basjdbaasda",
 "title": "Booking title",
 "description": "Booking description",
 "price": "20.99",
 "time": "2021-07-30 14:30:00"
}
```

_Response_:
```
[{
 "title": "Booking title",
 "description": "Booking description",
 "price": "20.99",
 "time": "2021-07-30 14:30:00"
}, ...]
```

## 4. Workshop

### 4.1 Subscribe
_Url_: **PUT** /subscribe/workshop-dl

_Request_:
```
 {
  "email": "johndoe@gmail.com"
 }
```

### 4.2 Get Subscriptions (admin)
_Url_: **GET** /subscription

_Request_:
```
{
 "access-token": "adlasndal131l3dmasdnaandadasuda1312basjdbaasda"
}
```

_Response_:
```
 [{
  "email": "johndoe@gmail.com",
  "subscribed": true
 }]
```

### 4.2 Unsubscribe (admin)
_Url_: **POST** /unsubscribe

_Request_:
```
 {
  "email": "johndoe@gmail.com",
  "access-token": "asdasdasasdasdasdasdadasda"
 }
```