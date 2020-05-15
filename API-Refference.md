
API url: https://iot-display.herokuapp.com/

Get information and messages of a display using 'displayId' in url.
```
GET display/get/<displayId>/
RES:
{
  display:{
    id: <ObjectID>,
    name: <String>,
    message: { text: <String>, time: <Date> },
    scheduled: <Array of Messages>,
    now: <currentTime>
  },
  error: <Exception>
}
```

Create a new display owned by a user using 'session' with 'name'.
```
POST display/new/
BODY:
{ name: <String>, session: <Session> }
RES:
{
  display:{
    id: <ObjectID>,
    name: <String>
  },
  error: <Exception>
}
```

Get the name of a display using 'displayId' in url.
```
GET display/name/get/<displayId>/
RES:
{
  display:{
    id: <ObjectID>,
    name: <String>,
  },
  error: <Exception>
}
```

Get all displays owned by user using 'session'.
```
POST display/get/all/
BODY: 
{ session: <Session> }
RES:
{
  displays:[
    {
      _id: <ObjectID>,
      name: <String>
    }, ...
  ],
  error: <Exception>
}
```

Set the name of the display using 'id' and 'session' with 'name'.
```
POST display/name/set/
BODY: 
{ id: <ObjectID>, name: <String>, session: <Session> }
RES:
{ 
  accepted: <Boolean>,
  error: <Exception>,
  echo: { 
    id: <ObjectID>,
    name: <String>,
    old: <String>
  }
}
```

Set the current message using 'display' and 'session' with 'message' and ['overrides'].
```
POST message/set/
BODY:
{ display: <ObjectID>, message: <String>, overrides: <Time/Date>, session: <Session> }
RES:
{
  accepted: <Boolean>,
  error: <Exception>, 
  echo:{ 
    display: <ObjectID>, 
    message: <String> 
  }
}
```

Schedule a future message using 'display' and 'session' with 'message' and 'time'.
```
POST message/schedule/
BODY:
{ display: <ObjectID>, message: <String>, time: <Time/Date>, session: <Session> }
RES:
{
  accepted: <Boolean>,
  error: <Exception>, 
  echo:{ 
    display: <ObjectID>,
    messageid: <ObjectID>
    message: <String>,
    time: <Time/Date>
  }
}
```

Remove scheduled message using 'messageid' and 'session'.
```
POST message/unschedule/ [WIP]
BODY:
{ messageid: <ObjectID>, session: <Session> }
RES:
{
  accepted: <Boolean>,
  error: <Exception>, 
  echo:{ 
    id: <ID>, 
    message: <String>,
    time: <Time/Date>
  }
}
```

Login using 'username' and 'password'.
```
POST login/
BODY:
{ username: <String>, pwd: <String> }
RES:
{
  accepted: <Boolean>,
  session: <Session>,
  error: <Exception>
}
```

Create a new account with 'username' and 'password'.
```
POST login/create/
BODY:
{ username: <String>, pwd: <String> }
RES:
{
  accepted: <Boolean>,
  username: <Username>,
  error: <Exception>
}
```