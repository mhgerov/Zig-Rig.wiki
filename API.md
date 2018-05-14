### GET /
* request: none
* response: landing page

### GET /home
* request: none
* response: dashboard page

### POST /api/login
* request:
```javascript
{
  username: "Boatywarrior",
  password: "it0uch3ddabo@t",
}
```
* response: `{redirect:"/home"}`

### POST /api/logout
* request: none
* response: `{redirect:"/"}`

### POST /api/signup
* request:
```javascript
{
  username: "Boatywarrior",
  password: "it0uch3ddabo@t",
}
```
* response: 200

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

### POST /api/project
* request: project object
* response: 200
Save new project

### GET /api/project/:id
* request: none
* response: project object

### POST /api/project/:id
* request: project object (changed attributes only)
* response: 200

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

### POST /api/template
* request: template object
* response: 200
Create new template object

### POST /api/template/:id
* request: template object (changed attributes only)
* response: 200




