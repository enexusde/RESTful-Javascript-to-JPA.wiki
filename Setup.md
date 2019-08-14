First, add this lines to your `pom.xml`:
```
<dependency>                                  
	<groupId>com.sotacms</groupId>        
	<artifactId>restfuljs2jpa</artifactId>
	<version>1.0.0-SNAPSHOT</version>     
</dependency>                                 
```

Add also a custom String mapper to your application. This is an jackson example:

```
@Named
public class DefaultStringSerializer implements StringSerializer {

	private final ObjectMapper om = new ObjectMapper();

	@Override
	public String utf8String(String unserialized) {
		try {
			return om.writeValueAsString(unserialized);
		} catch (JsonProcessingException e) {
			throw new RuntimeException(e);
		}
	}
}
```

Finally add the script to your application:

```<script src="jms/jsm.js"></script>```

Now you are able to build the JavaScript API:

`var api = build(jsm, 'jms/');`
