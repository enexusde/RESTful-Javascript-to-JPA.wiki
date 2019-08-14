Write is as easy as read (must setup first).

## Write a string
To set the username of an user your code might look like this:

```
api.User[0].name = 'Tom';
```

## Update a number
To increment the age of a person Mike your code might look like one of theese:
```
var mike = api.Person[0];
mike.age ++;
mike.age += 1;
mike.age = person.age + 1;
```