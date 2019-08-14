It is easy to read a string from an table.

## First row of a table
Assuming you have a table `User` and like to get the name of the first user. (After successfull setup-procedure)

```
console.log( api.User[0].name );
```

## All rows of a table
If you need all usernames you have to loop throu the elements:

```
for(var i =0; i < api.User.length; i++) {
  console.log(api.User[i].name);
}
```

## Row of a table by id 1234
To get the name of the User 1234 you need to do this:
```
console.log( api.User[api.User.load(1234)].name );
```

## Relations between entitys
Having users and roles and you like to get all role-names of user 1234 this might be your code:
```
var user = api.User[api.User.load(1234)];
for(var i =0; i < user.roles.length; i++) {
  console.log( user.roles[i].name );
}
```