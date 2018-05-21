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
    capacity: 2500, //in watts, can be null
  },
  loads: [
    {
      name: "Overhead Lights",
      current: 20,      //in amps
      phase: "single",
      connection: "L1",
      type: "resistive",
    },{
      name: "Industrial Fan",
      current: 50,  //in amps
      phase: "three",
      connection: null,
      type: "inductive",
    }
  ]
}
```
Loads can be three phase with null connection (in reality is connected to all 3). Or it is single phase where connection needs to be specified.
## Load Template
```javascript
{
  _id: Objectid(AAAA),
  user: Objectid(<ref to user>),
  name: "Industrial Fan",
  current: 50,       //in amps
  phase: "three",    //or "single"
  type: "inductive", //or "resistive"
}
```
