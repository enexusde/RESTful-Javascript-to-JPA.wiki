Welcome to the RESTful-Javascript-to-JPA wiki!

If I talk about primary-keys there is a difference between a index (Idx) and a number (No). The number (No) is for addressing array-elements only and the index (Idx) is the primary-key. You can not address array-elements by the index. To convert a Index into a Number please use the method `load`. In example:

```
  // wrong:
  var user = api.User[primaryKey];

  // right:
  var user = api.User[api.User.load(primaryKey)];

```