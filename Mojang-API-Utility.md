# Mojang API Utility Documentation

#### Add this variable to your class to import the api for use in the file
```java
private static final MojangApi mua = new MojangUtils();
```


##



##### `@Override public UUID parseUUID(final String s)`

<p> Parse to Type: UUID which is not a String but can be converted to one </p>

 * **Parameters:** `s` <p>
 * **Returns:** `UUID` <p>

##### `@Override public UUID getUUIDOfUsername(String username)`

<p> Pass In the Playername and it will search for it in the cache if it doesn't exist it will be pulled from mojang's api </p>

 * **Parameters:** `username` <p>
 * **Returns:** `UUID` <p>