This page contains some utility functions that will help you checking parameter types and working with the local storage.

### Table of Contents
1. [Check Types](#checkTypes)
2. [Local Storage](#localStorage)
3. [Miscellaneous](#misc)

***

## <a name="checkTypes">Check Types</a>
This is a list of functions that can specify whether a variable has the specified type or not. 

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

***

### <a name="localStorage">Local Storage</a>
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