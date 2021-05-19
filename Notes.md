### Register

**POST** /register
```
{
 "username": "abc@xyz.com",
 "name": "ABC xyz",
 "phone": "9876543210", // 10-digits
 "password": "#######"
}
```


### Login

**POST** /login
```
{
 "username": "ABC",
 "password": "###"
}
```

### Reset password
**POST** /reset-password
```
{
  "username": "abc@xyz.com"
}
```

### Create review (admin)
**PUT** /user-review
```
{
 "reviewType": "facebook", // facebook/instagram/medium
 "thumbnail": "admal1231madmlasda", // binary
 "date": "2021-0-01",
 "url": "http://fb.com....",
 "title" : "Amazing facilities",
 "author": "John Doe"
}

### Get reviews
**GET** all reviews
