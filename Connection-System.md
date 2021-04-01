# Connection Data Type

ConnectionDataType is enum that contains data types of connections.
- Boolean
- Float
- String
- Color
- Vector2

# Connection Types
ConnectionType is enum that contains types of connections.  
- Input
- Output  

# Connection Point
```C# 
SetValue(object _value)
``` 
This is used for setting value of connection point. _value is anything you want, but I recomend you to keep it within ConnectionDataType.
```C#
DisconnectAll()
```
Just disconects any connection from connectionpoint
```C#
Connect(int ConnectionID)
```
I think this is for connection between connections (by the way, this returns bool)
```C#
GetConnection(ConnectionPoint point)
```
Returns ConnectionData from connections
```C#
Constains(CollisionPoint point)
```
Idk