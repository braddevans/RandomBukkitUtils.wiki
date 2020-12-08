# Mojang API Utility Documentation

#### Add this variable to your class to import the api for use in the file
```java
private static final MojangApi mua = new MojangUtils();
```


##


## Avalable Functions

##### `parseUUID(String s)`

<p> Parse to Type: UUID which is not a String but can be converted to one </p>

 * **Input Parameters:** `string` <p>
 * **Output Returns:** `UUID` <p>

##

##### `getUUIDOfUsername(String username)`

<p> Pass In the Playername and it will search for it in the Memory cache if it doesn't exist it will be pulled from mojang's api </p>

 * **Input Parameters:** `username` <p>
 * **Output Returns:** `UUID` <p>