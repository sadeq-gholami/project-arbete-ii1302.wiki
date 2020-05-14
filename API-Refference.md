
API url: https://iot-display.herokuapp.com/
```
GET display/get/<displayId>/
RES:
{
  display:{
    id: <ObjectID>,
    name: <String>,
    message: <String>,
    scheduled: <Array of Messages>,
    now: <currentTime>
  },
  error: <Exception>
}
```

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






POST login/
BODY:
{ username: <String>, pwd: <String> }
RES:
{
accepted: <Boolean>,
session: <Session>,
message: <String>,
error: <Exception>
}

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