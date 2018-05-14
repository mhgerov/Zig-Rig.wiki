### GET /
* body: none
Retrieve landing page, redirect to dashboard page if logged in
### GET /home
* body: none
Retrieve dashboard page
### POST /api/login
* body:
```javascript
{
  username: "Boatywarrior",
  password: "it0uch3ddabo@t",
}
```
Send credentials to sign in to dashboard
### POST /api/signup
* body:
```javascript
{
  username: "Boatywarrior",
  password: "it0uch3ddabo@t",
}
```