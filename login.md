# Login

This API is used for Authentication with Username and Password

## Request

### URL
Method: `POST`

`{{baseURL}}:{{port}}/login`

### Authentication

`Authorization:Basic Auth`

| Field  | Data Type | Required | Description |
| ------------- | ------------- |------------- |------------- |
|Username| String| Yes | |
|Password| String | Yes ||

Sample Request Header
```
Authorization: Basic ZGV2Lm1pbnBob25lQGdtYWlsLmNvbTpQQHNzdzByZA==
```

### 200 OK Sample Response Body
```
{
    {
        "token": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJtd2luQG1pdS5lZHUiLCJhdXRoIjpbeyJhdXRob3JpdHkiOiJzdHVkZW50In1dLCJpYXQiOjE2Mzk1ODIzMTYsImV4cCI6MTYzOTU4NTkxNn0.lzbnNbFovL2Ds11D2z4SdhsMP6-2_0hMi7fUS0Ut5wc",
        "type": "jwt",
        "expirySeconds": 3600
    }
}
```