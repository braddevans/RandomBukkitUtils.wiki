# Sign API Utility Documentation

#### Add this variable to your class to import the api for use in the file
```java
private static final SignUtilsApi sua = new SignUtils();
```


##


## Avalable Functions

#### `updateSign(SignChangeEvent event, final String[] lines)`

##### Updates A sign in the world From the event action Passed Into it with the lines passed from the function

 * **Input Parameters:** `SignChangeEvent` <p>
 * **Input Parameters:** `String[]` <p>
 * * **Notes: when passing in the string[] set "" on lines that dont need text or the function will throw a out of bounds error**

```java
@EventHandler
public void onSignPlace(final SignChangeEvent event) {
    final Player player = event.getPlayer();
    final String[] lines = event.getLines();
    updateSign(event, lines);
}
```

```java
    // the code below will create the sign event and call it to trigger the below function
    updateSign(new SignChangeEvent(location.getBlock(), sender, lines), lines)
```

##

#### `removeSignAt(Location loc, boolean DropsItem)`

##### Will Delete a sign at a Given Location it will either drop the sign item or when passing in the boolean `false` it will just delete it without dropping an item

#### Location: world x y z location;
#### Boolean: will the block drop its item

 * **Input Parameters:** `Location` <p>
 * **Input Parameters:** `Boolean` <p>