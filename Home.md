# Welcome to the _karakana_server_microservice_ wiki!


**Table of contents**
1. [Author](#author)
2. [About Project](#about)
3. [Features](#features)
- [Documentation on the authentication development features](#authentication)
- [Registration](#registration)
- [Login](#login)
- [Email verification](#emailverification).
- Password reset.
- User roles.
# Author
This is a fullstack capstone project developed by [Kimani John](https://kimanijohn.netlify.app/)
<br>
**Back-end:** Django, SQL databases, Swagger and DRF || **Front-end:** Vite and React with Redux

# About Project
The base URL variable is set depending on environment primarily revolving between production, testing or development.
# Features
## Authentication
**Notice:** All users in the application belong to the custom User model with custom user creation and super admin creation functions.

### User data/attributes
1. Email
    - All user accounts require valid email upon creation verification and activation.
    - Each user account is a specific email address one email address can only belong to one account.
2. Username
    - This field is a unique system identifier therefore each user should have a unique username.
3. is_verified
    - This field is solely for maintenance. Upon creation each user account email address should be verified.
    - Unverified accounts are accessed periodically and subjected to termination.
4. is_active
    - New accounts are marked to be active.
    - In active accounts are flagged periodically and could subjected to termination.
5. is_staff
    - Default user accounts have no staff permissions to directly interact with models.
6. created_at
    - This field provided information about when the user registered and successfully joined this platform.
7. updated_at
    - This field provided data on when a user instance was changed or updated for maintenance purposes.

## Registration

**Endpoint:** {{BASE_URL}}/api/v1/auth/register/
<br>
**Body{JSON}:**
```bash
{
    "email": "validEmailAdress@email.com",
    "username": "tasteBolder",
    "password": "youCanNeverGuess"
}
```
**Response:**
```bash
{
    "email": "validEmailAdress@email.com",
    "username": "tasteBolder"
}
```

***

_Postman Snippet:_
<br>
![image](https://user-images.githubusercontent.com/93381464/222202920-a6b4c1ae-fef4-4beb-bcb3-3d6dc0a0c895.png)

## Login
**Endpoint:** {{BASE_URL}}/api/v1/auth/login/
<br>
**Body{JSON}:**
```bash
{
    "email": "validEmailAdress@email.com",
    "username": "tasteBolder",
    "password": "youCanNeverGuess"
}
```
**Response:**
```bash
{
    "email": "validEmailAdress@email.com",
    "username": "tasteBolder",
    "tokens": "{'refresh-token' : 'xxx-yyy-zzz'},{'access-token':'xxx-yyy-zzz'}"
}
```

_Postman snippet of a verified user account._
<br>
![image](https://user-images.githubusercontent.com/93381464/222206159-eacf1bda-7a2d-4b75-8578-da2121fc525c.png)


## Email verification

