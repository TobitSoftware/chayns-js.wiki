This page contains some utility functions that will help you checking parameter types and working with the local storage.

### Table of Contents
1. [Check Types](#checkTypes)
2. [Local Storage](#localStorage)
3. [Miscellaneous](#miscellaneous)

## <a name="checkTypes">Check Types</a>
This is a list of functions that can specify whether a variable has the specified type or not. 

* chayns.utils.isHex(parameter, boolean) <br>
  //second parameter determines if shorthand hexadecimals are allowed
* chayns.utils.isArray(parameter)
* chayns.utils.isBLEAdress(parameter)
* chayns.utils.isPresent(parameter)
* chayns.utils.isBlank(parameter)
* chayns.utils.isDate(parameter)
* chayns.utils.isDefined(parameter)
* chayns.utils.isFormData(parameter)
* chayns.utils.isFunction(parameter)
* chayns.utils.isGUID(parameter)
* chayns.utils.isMacAdress(parameter)
* chayns.utils.isNumber(parameter)
* chayns.utils.isObject(parameter)
* chayns.utils.isPromise(parameter)
* chayns.utils.isString(parameter)
* chayns.utils.isUUID(parameter)
* chayns.utils.isUndefined(parameter)
* chayns.utils.isDeferred(parameter)
* chayns.utils.isJwt(parameter)
* chayns.utils.isUrl(parameter)

## <a name="localStorage">Local Storage</a>
The localStorage stores data into the cache of a browser. The data will not be deleted when the browser is closed and will be available on the next use.

**Supported Platforms**
* Android
* iOS
* ChaynsWeb

***

### chayns.utils.ls.set(key, value)
Assignes the value to the key and saves it into the local storage.

**Parameter**
* key : string - The key that should be assigned to the value.
* value : string - The value you want to store.

```JavaScript
chayns.utils.ls.set('myKey', 'myValue');
```

***

### chayns.utils.ls.get(key)
Retrieves the value that is assigned to the key.

**Parameter**
* key : string - The key of the entry you want to receive.

```JavaScript
chayns.dialog.alert('', chayns.utils.ls.get('myKey'));
```

***

### chayns.utils.ls.remove(key)
Removes the value from the local storage.

**Parameter**
* key : string - The key of the entry you want to remove.

```JavaScript
chayns.utils.ls.remove('myKey')
```

*** 

### chayns.utils.ls.removeAll()
Clears the local storage (WARNING: ALL entries will be deleted!).

```JavaScript
chayns.utils.ls.removeAll()
```

## <a name="miscellaneous">Miscellaneous</a>
These functions will support you in different situation but don't refer to the other categories. Take a look at the table of contents to get an overview of the additional chayns functions.

### Table of Contents
* [chayns.utils.getJwTPayload](#getJwtPayload)
* [chayns.utils.mod](#mod)
* [chayns.utils.trim](#trim)
* [chayns.utils.replacePlaceholder](#replacePlaceholder)
* [chayns.utils.mixColor](#mixColor)
* [chayns.utils.getScaledImageUrl](#imgUrl)

***

### <a name="getJwtPayload">chayns.utils.getJwtPayload(tobitAccessToken)</a>
Returns the Payload of a tobit accesstoken.

**Parameter**
* tobitAccessToken : string - The tobitAccessToken from the current user object.

**Result**
* FacebookUserID : string - The id of the users facebook profile.
* FirstName : string - The firstname of the current user.
* LastName : string - The lastname of the current user.
* PersonID : string - The personId of the current user. For internal usage.
* LocationID : int - The id of the location this accessToken was generated.
* TobitUserID : int - The id of the current tobit user.
* LoginType : int - Specifies whether the user has logged in via facebook or chayns login.
* isAdmin : boolean - If true the user is member of the chayns manager uac group.

```JavaScript
console.log(chayns.utils.getJwtPayload(chayns.env.user.tobitAccessToken));
```

***

### <a name="mod">chayns.utils.mod(number, modulo)
Gets the modulo of a number.

**Parameter**
* number : int - An integral.
* modulo : int - The modulo must be smaller than the number.

```JavaScript
chayns.dialog.alert('', chayns.utils.mod(28, 5));
```

*** 

### <a name="trim">chayns.utils.trim(text)</a>
Deletes unused spaces before and after the text.

**Parameter**
* text : string - The text that should be formatted.

**Result**
* trimmedText : string - The text that got trimmed.

```JavaScript
chayns.dialog.alert('Value', chayns.utils.trim('    Hello World   '))
```

***

### <a name="replacePlaceholder">chayns.utils.replacePlaceholder(text, replacements)</a>
Replaces placeholder in a text.

**Parameter**
* text : string - Text with placeholders
* parameters : object[] - List of key value pair to replace the placeholders. See the example for more information.

```JavaScript
chayns.dialog.alert('Value', chayns.utils.replacePlaceholder('Hallo##name##', [{
 'key': 'name', //the key to replace in the string
 'value': chayns.env.user.name //the value to replace the placeholder with
}]));
```

***

### <a name="mixColor">chayns.utils.mixColor(hex, hex, saturation)</a>
This method mixes to color codes (hex values) and returns the result color with the given saturation.

**Parameter**
* color1 : string - Hex value.
* color2 : string - Hex value.
* saturation : int - Saturation of the returned color.

**Result**
* color : string - Hex value. 

```JavaScript
console.log(
  chayns.utils.mixColor('#789eee', '#abceee', 75)
);
```

***

### <a name="imgUrl">chayns.utils.getScaledImageUrl(url, height, width, preventWebP)</a>
This method generates optimized image URLs for tsimg.space and tsimg.cloud image URLs.

**Parameter**
* url : string - Image URL.
* height (optional) : int - Height the image should have. If set to null or 0, the height won't be set.
* width (optional) : int - Width the image should have. If set to null or 0, the width won't be set.
* preventWebP (optional) : bool - Prevent webP usage.

**Result**
* url : string - Scaled/optimized URL. 

```JavaScript
console.log(
  chayns.utils.getScaledImageUrl("https://tsimg.cloud/59140-09519/487ed957cce6f7c0cc5fa770a4d3c359ec71d0ac.jpg",200, 200)
);
```

