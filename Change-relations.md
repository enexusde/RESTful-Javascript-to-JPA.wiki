## Update one-to-many.

To remove child Tom from a mother Jenny your code might look like this:

```
var tom = api.Child[0];
var jenny = api.Mother[0];
jenny.childs.splice(jenny.childs.indexOf(tom));
```

## Update many-to-many

To add a user Root to a group Admins your code might look like this:

```
var admins = api.Group[0];
var root = api.User[0];
admins.members.put(root);
```