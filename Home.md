Welcome to the nepuro wiki!
###### editinf now
# Path Variable  
`"[:pathVariableName]"`

To get path variable value.
```dart
@Call.path("pathVariableName") String foo
```

exmaple↓  
```dart
@Path.get("/Hello/[:name]")
hello(@Call.path("name") String name){
  return Response("Hello $name");
}
```

# Path Variable With RegExp
Place "r" before the `[` and path.  
`r"/r[RegExp:pathVariableName]"`

exmaple↓  
```dart
@Path.get(r"/Plus/r[\d:first]/r[\d:second]")
plus(@Call.path("first") int first, @Call.path("second") int second) {
  return Response.ok("first + second = ${first + second}")..text();
}
```