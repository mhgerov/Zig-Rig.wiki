### GET /
* request: none
* response: landing page
* function: Displays landing page

### GET /home
* request: none
* response: dashboard page
* function: Displays dashboard page

### POST /api/login
* request:
```javascript
{
  username: "Boatywarrior",
  password: "it0uch3ddabo@t",
}
```
* response: `{redirect:"/home"}`
* function: Logs user in and creates authentication token

### POST /api/logout
* request: none
* response: `{redirect:"/"}`
* function: Logs out and destroys authentication token

### POST /api/signup
* request:
```javascript
{
  username: "Boatywarrior",
  password: "it0uch3ddabo@t",
}
```
* response: 200
* function: creates new user account, then logs into dashboard page

### GET /api/project
* request: none
* response:
```javascript
{
  projects: [
    {
      _id: "Objectid(fwoeihis38)",
      name: "Project 1",
    },{
      _id: "Objectid(twoelhiq38)",
      name: "Project 2",
    },{
      _id: "Objectid(twoelhiq438)",
      name: "Project 3",
     }
  ]
}
```
* function: returns list of projects associated with user to open/delete

### POST /api/project
* request: project object
* response: 200
* function: Save new project

### GET /api/project/:id
* request: none
* response: project object
* function: opens previously saved project

### POST /api/project/:id
* request: project object (changed attributes only)
* response: 200
* function: saves modifications of open project

### DELETE /api/project/:id
* request: none
* response: 200
* function: deletes entire project

### GET /api/template
* request: none
* response:
```javascript
{
  templates: [
	  {
      _id: "Objectid(AAAA)",
      name: "Kitchen Trailer",
      voltage: 208,
      current: 50,
    },{
      _id: "Objectid(AAAA)",
      name: "Anterior Lights",
      voltage: 208,
      current: 15,
    }
  ]
}
``` 
* function: Retrieves user's saved load templates

### POST /api/template
* request: template object
* response: 200
* function: Create new template object

### POST /api/template/:id
* request: template object (changed attributes only)
* response: 200
* function: save edits to already created load templates




