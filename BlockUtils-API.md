# BlockUtils API Documentation

#### Add this variable to your class to import the api for use in the file
```java
private static final BlockUtilApi bua = new BlockUtils();
```


##


## Avalable Functions

#### `getLocString(location)`

##### get Location as string (WORLD,X,Y,Z)

 * **Input Parameters:** `Location` <p>
 * **Output Parameters:** `String` <p>


##


#### `getLocationFromString(locString)`

##### pass in location string formatted as (WORLD,X,Y,Z)

 * **Input Parameters:** `String` <p>
 * **Output Parameters:** `Location` <p>

#### `getTargetBlock(player)`

##### pass in player and get targeted block

 * **Input Parameters:** `Player` <p>
 * **Output Parameters:** `Block` <p>