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
## Update a boolean
To toggle the user Mike active your code might look like one of theese:

```
var mike = api.Person[0];
mike.active != mike.active;
if (!mike.active){
  mike.active=true;
}
mike.active |= true;
```

## Update byte-arrays
If you like to set lucky-numbers of a user your code might look like this:

```
api.User[0].luckyNumbers= [4,12,48];
```
## Add new rows
To add a new row to the database you have to use the `push` method.
### Detached
```
api.User.push({firstname:'Max',lastname:'Mustermann'});
api.User.push({firstname:'Max',lastname:'Mustermann'}, callback);
var userNo = api.User.push({firstname:'Max',lastname:'Mustermann'});
```

### Attached
To add a complex entity including relations you must specify the index of the target-relation, not the primary-key.
```
var salId = 1;  // The primary key of the tuple SALTUATION
var salNo = api.Salutation.load(salId);
api.Person.push({firstName:'Tom', surName:'Dow', salutation: salNo});
```


### Delete an entity
To delete an entity from the database you could use the remove() method.
```
api.Person[0].remove();
```
You could add a callback:
```
api.Person[0].remove(function(){});
```