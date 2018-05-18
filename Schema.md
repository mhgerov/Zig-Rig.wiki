## User
```javascript
{
  _id: Objectid(AAAA),
  username: "picklerick89",
  password: "$A$23qo83hd8ghw9d83jd",
} 
```
## Project
```javascript
{
  _id: Objectid(AAAA),
  name: "Scene 5 Film Shoot",
  user: Objectid(<ref to user>),
  generator: {
    output: "208/120V 4-wire 3-phase", //or "240/120V 3-wire single-phase"
    capacity: 2500,
  },
  loads: [
    {
      name: "Overhead Lights",
      current: 100,
      voltage: 120,
      connections: ["L1","N"]
    },{
      name: "Trailer",
      current: 50,
      voltage: 208,
      connections: ["L2","L3"]
    }
  ]
}
```
## Load Template
```javascript
{
  _id: Objectid(AAAA),
  user: Objectid(<ref to user>),
  name: "Kitchen Trailer",
  voltage: 208,
  current: 20,
}
```
