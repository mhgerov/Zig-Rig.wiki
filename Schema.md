## User
Stored in Auth0. Local Storage will contain user's unique Auth0_ID.
## Project
```javascript
{
  _id: Objectid(AAAA),
  name: "Scene 5 Film Shoot",
  user: AUTH0_ID,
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
  user: AUTH0_ID,
  name: "Industrial Fan",
  current: 50,       //in amps
  phase: "three",    //or "single"
  type: "inductive", //or "resistive"
}
```
