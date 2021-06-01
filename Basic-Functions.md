To implement dynamic content or to use function like a login or native smartphone functions, you can use the JavaScript Library. With the binding of the JavaScript file, you will be able to get access to several chayns functions. This list contains basic chayns functions.

### Table of Contents

*   [chayns.login(parameters)](#login)
*   [chayns.logout(logoutType)](#logout)
*   [chayns.addAccessTokenChangeListener(callback)](#addAccessTokenChangeListener)
*   [chayns.removeAccessTokenChangeListener(callback)](#removeAccessTokenChangeListener)
*   [chayns.refreshAccessToken()](#refreshAccessToken)
*   [chayns.activateAdminMode(callback)](#activateAdminMode)
*   [chayns.deactivateAdminMode(callback)](#deactivateAdminMode)
*   [chayns.addAdminSwitchListener(callback, forceReload)](#addAdminSwitchListener)
*   [chayns.removeAdminSwitchListener(callback)](#removeAdminSwitchListener)
*   [chayns.getUser(config)](#getUser)
*   [chayns.allowRefreshScroll()](#allowRefreshScroll)
*   [chayns.disallowRefreshScroll()](#disallowRefreshScroll)
*   [chayns.addOnActivateListener(callback)](#addOnActivateListener)
*   [chayns.removeOnActivateListener(callback)](#removeOnActivateListener)
*   [chayns.addNetworkChangeListener(callback)](#addNetworkChangeListener)
*   [chayns.removeNetworkChangeListener(callback)](#removeNetworkChangeListener)
*   [chayns.addNfcListener(callback)](#addNfcListener)
*   [chayns.removeNfcListener(callback)](#removeNfcListener)
*   [chayns.scanQRCode()](#scanQRCode)
*   [chayns.cancelScanQrCode()()](#cancelScanQrCode)
*   [chayns.createQRCode(text)](#createQRCode)
*   [chayns.navigateBack()](#navigateBack)
*   [chayns.selectTapp(tapp, parameter)](#selectTapp)
*   [chayns.openUrl(config)](#openUrl)
*   [chayns.closeUrl()](#closeUrl)
*   [chayns.openUrlInBrowser(url)](#openUrlInBrowser)
*   [chayns.getGeoLocation()](#getGeoLocation)
*   [chayns.addGeoLocationListener(callback)](#addGeoLocationListener)
*   [chayns.removeGeoLocationListener(callback)](#removeGeoLocationListener)
*   [chayns.getAvailableSharingServices()](#getAvailableSharingServices)
*   [chayns.share(config)](#share)
*   [chayns.intercom.sendMessageToUser(userId, config)](#)
*   [chayns.intercom.sendMessageToGroup(groupId, config)](#)
*   [chayns.intercom.sendMessageToPage(config)](#)
*   [chayns.enableDisplayTimeout()](#enableDisplayTimeout)
*   [chayns.disableDisplayTimeout()](#disableDisplayTimeout)
*   [chayns.setSubTapp(config)](#setSubTapp)
*   [chayns.removeSubTapp(config)](#removeSubTapp)
*   [chayns.vibrate(pattern)](#vibrate)
*   [chayns.getWindowMetrics()](#getWindowMetrics)
*   [chayns.addWindowMetricsListener(callback, startCall)](#addWindowMetrics)
*   [chayns.removeWindowMetricsListener(callback)](#removeWindowMetrics)
*   [chayns.setHeight(config)](#setHeight)
*   [chayns.scrollToY(position)](#scrollToY)
*   [chayns.addScrollListener(callback, throttle)](#addScrollListener)
*   [chayns.removeScrollListener(callback, throttle)](#removeScrollListener)
*   [chayns.setScreenOrientation(orientation)](#setScreenOrientation)
*   [chayns.findSite(name, skip, take)](#findSite)
*   [chayns.findUser(name, skip, take)](#findUser)
*   [chayns.getLastPushNotification()](#getLastPushNotification)
*   [chayns.getWebviewOptions()](#getWebviewOptions)

**All functions listed below are supported on Android, iOS and in the chaynsWeb, if not mentioned separately.**

* * *

### <a name="login">chayns.login(parameters)</a> - [Snippet](https://github.com/TobitSoftware/chayns-snippets/blob/master/Frontend/Login.md)

This method will show a login dialog where the user has the opportunity to log in. After a successful login, the tapp will perform a reload by default. Check our snippet for a solution without reloading. 

**Parameter**

*   parameters : string[] - The parameters that will be passed to the chayns.env after logging in (use chayns.env.parameters).

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">login</span>([<span class="pl-s"><span class="pl-pds">"</span>parameter=append<span class="pl-pds">"</span></span>]);</pre>

</div>

* * *

### <a name="logout">chayns.logout(logoutType)</a>

This method will prevent reloading and sets a callback after switching the admin mode. 

**Parameter**

*   logoutType : int - The type to logout. chayns.logoutType contains the different formats and it specific values.

```javascript
  chayns.logout(chayns.logoutType.FORCE);
```

* * *

### <a name="addAccessTokenChangeListener">chayns.addAccessTokenChangeListener(callback)</a>

This method will prevent reloading and adds a callback to the queue of functions called after a login or logout.

**Parameter**

*   callback: function - The function which will be added to the queue.

```javascript
  chayns.addAccessTokenChangeListener(console.log);
```

* * *

### <a name="removeAccessTokenChangeListener">chayns.removeAccessTokenChangeListener(callback)</a>

This method will remove a callback from the queue of function which will be called after a login or logout.

**Parameter**

*   callback: function - The function which will be removed from the queue.

```javascript
  chayns.removeAccessTokenChangeListener(console.log);
```

* * *

### <a name="refreshAccessToken">chayns.refreshAccessToken()</a>

This method will refresh the access token.

* * *

### <a name="activateAdminMode">chayns.activateAdminMode()</a>

This method will activate the admin mode.

```javascript
  chayns.activateAdminMode();
```

* * *

### <a name="deactivateAdminMode">chayns.deactivateAdminMode()</a>

This method will deactivate the admin mode.

```javascript
  chayns.deactivateAdminMode();
```

* * *

### <a name="addAdminSwitchListener">chayns.addAdminSwitchListener(callback, forceReload = true)</a>

This method will prevent reloading and adds a callback to the queue of functions called after switching the admin mode. If the function is called with forceReload false the tapp will reload.

**Parameter**

*   callback: function - The function which will be added to the queue.

```javascript
  chayns.addAdminSwitchListener(console.log);
```

* * *

### <a name="removeAdminSwitchListener">chayns.removeAdminSwitchListener(callback)</a>

This method will remove a callback from the queue of functions called after switching the admin mode. 

**Parameter**

*   callback: function - The function which will be removed from the queue.

```javascript
  chayns.removeAdminSwitchListener(console.log);
```

* * *

### <a name="getUser">chayns.getUser(config)</a>

This method returns user information for a specific user. You have to provide one of the parameters listed below.

**Parameter**

*   config : object - Has to contain one of the following parameters.
*   accessToken : string - Use chayns.env.user.tobitAccessToken.
*   userId : int - Use chayns.env.user.id.
*   fbId : string - Only works if logged in via facebook. Use chayns.env.user.facebookId.
*   personId : string - Use chayns.env.user.personId.

**Result**

*   FacebookID : string - The id of the users facebook profile. Chayns users will get an empty string at this point.
*   FirstName : string - The first name of the user.
*   LastName : string - The last name of the user.
*   PersonID : string - The personId of the user.
*   UserFullName : string - Returns the full name.
*   UserID : int - The userId of the user.

```javascript
  chayns.getUser({
    'userId': chayns.env.user.id
  }).then(console.log);
```

* * *

### <a name="allowRefreshScroll">chayns.allowRefreshScroll()</a>

Enables pull down to refresh, if disabled using chayns.disallowRefreshScroll().

**Supported Platforms**

*   Android
*   iOS
*   myChaynsApp
*   chaynsWebMobile

```javascript
chayns.allowRefreshScroll();
```

* * *

### <a name="allowRefreshScroll">chayns.disallowRefreshScroll()</a>

Disables pull down to refresh.

**Supported Platforms**

*   Android
*   iOS
*   myChaynsApp
*   chaynsWebMobile

```javascript
chayns.disallowRefreshScroll();
```

* * *

### <a name="addOnActivateListener">chayns.addOnActivateListener(callback)</a>

This method adds a callback to a queue which will be executed when the tapp gets displayed or hidden. It returns an int value that lets you specify the event.

**Supported Platforms**

*   Android
*   iOS
*   Web

**Parameter**

*   callback : function - Will be added to the queue.

**Result**

*   tappEvent : int - Values: Displayed(0), Hidden(1)

````javascript
chayns.addOnActivateListener(console.log);
````

* * *

### <a name="addOnActivateListener">chayns.removeOnActivateListener(callback)</a>

This method removes a callback from a queue which will be executed when the tapp gets displayed or hidden.

**Supported Platforms**

*   Android
*   iOS
*   Web

**Parameter**

*   callback : function - Will removed from the queue.

````javascript
chayns.removeOnActivateListener(console.log);
````

* * *

### <a name="addNetworkChangeListener">chayns.addNetworkChangeListener(callback)</a>

This method allows you to watch the current network type and especially whether the user is connected to the internet.

**Supported Platforms**

*   Android
*   iOS

**Parameter**

*   callback : function - Will be executed if the tapp gets displayed or hidden.

**Result**

*   isConnected : boolean - Values: Connected(1), Disconnected(0)
*   type : int - Values: No_Network(0), Network(1 to 17)

````javascript
chayns.addNetworkChangeListener(console.log);
````

* * *

### <a name="removeNetworkChangeListener">chayns.removeNetworkChangeListener(callback)</a>

This method removes a callback from the networkChangeListener queue.

**Supported Platforms**

*   Android
*   iOS

**Parameter**

*   callback : function - Will be removed from the queue.

````javascript
chayns.removeNetworkChangeListener(console.log);
````

* * *

### <a name="addNfcListener">chayns.addNfcListener(callback)</a>

Starts NFC detection and adds a callback function to the queue, that will be called when a NFC device or card is getting in contact to the smartphone.

**Supported Platforms**

*   Android
*   myChaynsApp

**Parameter**

*   callback : function(result) - Will be executed on nfc detection. It returns the detected id.

**Result**

*   isConnected : boolean - Values: Connected(1), Disconnected(0)
*   type : int - Values: No_Network(0), Network(1 to 17)

```javascript
chayns.addNfcListener(console.log);
```

* * *

### <a name="removeNfcListener">chayns.removeNfcListener(callback)</a>

Removes a callback function from the queue, that will be called when a NFC device or card is getting in contact to the smartphone.

**Supported Platforms**

*   Android
*   myChaynsApp

**Parameter**

*   callback : function(result) - Will be removed from the queue.

```javascript
chayns.removeNfcListener(console.log);
```

* * *

### <a name="scanQRCode">chayns.scanQRCode()</a>

This function activates the camera to scan a QR-Code. As result the QR-Code value will be returned in a promise.

**Supported Platforms**
*   Android
*   iOS
*   myChaynsApp

**Parameter**
* cameraType (optional) : int - Define which camera to use. (0: default, 1: back, 2: front)
* timeout (optional) : int - Timeout in seconds after which the QR scan will be canceled.

```JavaScript
//Use frontcamera(type: 1), cancel after 60 seconds
chayns.scanQRCode(1, 60).then(function(result) {
  chayns.dialog.alert(null, result);
});
```

* * *

### <a name="cancelScanQrCode">chayns.cancelScanQrCode()</a>

This function cancels the QR code scanning.

```JavaScript
chayns.cancelScanQrCode();
```

* * *

### <a name="createQRCode">chayns.createQRCode(text)</a>

Creates a QR code from a string that, for example, contains an URL to your website. In the web version it returns the Url to the generated image and in the apps the result will be a base64 encoded string-image.

**Parameter**
* text : string - The text to generate as qr code.

````javascript
chayns.createQRCode('https://tobit.software').then(console.log);
````

* * *

### <a name="navigateBack">chayns.navigateBack()</a>

This function navigates you to the previous site.

````javascript
chayns.navigateBack();
````

* * *

### <a name="selectTapp">chayns.selectTapp(tapp, parameter)</a>

Switch to another Tapp.

**Parameter**

*   tapp : object - The id, internalName, showName or position of the tapp to switch to. You can also set a siteId if the tapp is on another site.
*   parameter (optional) : string - Parameters that will be passed to the new tapp.

````javascript
chayns.selectTapp({
  'showName': 'Welcome!'
}, "parameter=set");
````

* * *

### <a name="openUrl">chayns.openUrl(config)</a>

Opens an URL in the chayns environment.

**Parameter**

*   config : object - Containing the following parameters.
*   url : string - The URL of the website.
*   title - (optional) : string - The title that will be showed on the top of the content of the Url.
*   exclusiveView - (optional) : boolean - View without bars.
*   darkenBackground - (optional/ only web) : boolean - Defines wether the background should be dark or not.
*   fullSize - (optional/ only web) : boolean - Defines wether the Url should be opened in an full size or not.
*   width - (optional/ only web) : number - Width of the opened window.
*   chayns - (optional/ only app): boolean - Use location webView

````javascript
chayns.openUrl({
  url: 'https://en.tobit.software/chayns?tappId=1'
});
````

* * *

### <a name="closeUrl">chayns.closeUrl()</a>

This method allows you to close an url that was opened by openUrl().

**Supported Platforms**

*   Android
*   iOS

````javascript
chayns.closeUrl();
````

* * *

### <a name="openUrlInBrowser">chayns.openUrlInBrowser(url)</a>

Opens a URL in the default browser.

**Parameter**

*   url : string - The url of the resource to open.

````javascript
chayns.openUrlInBrowser('https://tobit.software/');
````

* * *

### <a name="getGeoLocation">chayns.getGeoLocation()</a>

This method determines your location. If you want to track a route, use addGeoLocationListener.

**Result**

*   longitude : double - The longitude of the current position.
*   latitude : double - The latitude of the current position.
*   accuracy : double - The accuracy of the current position.

In case of an error, the promise will be rejected with the following result:

*   code : integer - The error code
*   message : string - The error message

````javascript
chayns.getGeoLocation().then(function(result) {
  chayns.dialog.alert(null, JSON.stringify(result));
}).catch(function(error){
  chayns.dialog.alert("Error", JSON.stringify(error))
});
````

* * *

### <a name="addGeoLocationListener">chayns.addGeoLocationListener(callback)</a>

This adds a listener to determine your location.

* * *

### <a name="removeGeoLocationListener">chayns.removeGeoLocationListener(callback)</a>

This removes a listener to determine your location.

* * *

### <a name="getWindowMetrics">chayns.getWindowMetrics()</a>

Returns the window metrics.

**Supported Platforms**

*   ChaynsWeb
*   Android
*   iOS

**Result**
* height: int - the heigth
* scrollTop: int - height to scroll to top
* windowHeight: int - full height of the window
* pageYOffset: int - the y offset of the page
* frameX: int - the x offset of the tapp
* frameY: int - the y offset of the tapp

```javascript
chayns.getWindowMetrics().then(console.log)
```

* * *

### <a name="addWindowMetrics">chayns.addWindowMetricsListener(callback, startCall)</a>

This adds a listener to get the actual height of the tapp. Set startCall to get the callback function called directly.

**Supported Platforms**

*   ChaynsWeb
*   Android
*   iOS

**Result**
* int - the height

```javascript
chayns.addWindowMetricsListener(console.log, true);
```

***

### <a name="removeWindowMetrics">chayns.removeWindowMetricsListener(callback)</a>

This removes a listener added using addWindowMetricsListener().

**Supported Platforms**

*   ChaynsWeb
*   Android
*   iOS

```javascript
chayns.removeWindowMetricsListener(console.log);
```

***

### <a name="share">chayns.share(config)</a>

This method allows you to share an image or a text. SharingApps can be found in chayns.sharingApp or by using chayns.getAvailableSharingServices().

**Supported Platforms**

*   Android
*   iOS

**Parameter**

*   config : object - An object containing the following parameters.
*   title (optional) : string - Title of the message.
*   text : string - Message body.
*   imageUrl (optional) : string - Title of the message.
*   sharingApp : int - App to share. See chayns.sharingApp.
*   sharingAndroidApp (optional) : string - To share on specific application. Only for Android.

````javascript
chayns.getAvailableSharingServices().then(function(result) { 
  chayns.share({
    title: 'Title',
    text: 'Text',
    imageUrl: 'https://chayns.tobit.com/storage/60038-22141/Images/icon-57.png',
    sharingApp: result.retVal.availableSharingApps[0]
  });
});
````

* * *

### <a name="getAvailableSharingServices">chayns.getAvailableSharingServices()</a>

This method returns a list of installed share/social media apps.

**Supported Platforms**

*   Android
*   iOS

**Result**

*   availableSharingApps : int[] - An array containing internal ids for different sharing apps.

````javascript
chayns.getAvailableSharingServices().then(console.log);
````

* * *

### <a name="sendMessageToUser">chayns.intercom.sendMessageToUser(userId, config)</a> - [Snippet](https://github.com/TobitSoftware/chayns-snippets/blob/master/Frontend/IntercomMessageToUser.md)

Sends an intercom message to the user that belongs to the ID.

**Parameter**

*   userId : number - The id of the user you want to contact.
*   object : object - Has to contain the property text.
*   text : string - The message you want to send.

````javascript
chayns.intercom.sendMessageToUser(userId, {
  text: 'Hi this is a message.'
}).then((data) => {            
   if(data.status === 200)
       chayns.dialog.alert('','thank you');
});
````

* * *

### <a name="sendMessageToGroup">chayns.intercom.sendMessageToGroup(groupId, config)</a>

Sends an intercom message to the group that belongs to the ID.

**Parameter**

*   groupId : string - The id of a group of the current site.
*   object : object - Has to contain the property text.
*   text : string - The message you want to send.

````javascript
chayns.intercom.sendMessageToGroup(1, { //groupId 1 = chayns manager
  text: 'Hi this is a message.'
}).then((data) => {            
   if(data.status === 200)
       chayns.dialog.alert('','thank you');
});
````

* * *

### <a name="sendMessageToPage">chayns.intercom.sendMessageToPage(config)</a> - [Snippet](https://github.com/TobitSoftware/chayns-snippets/blob/master/Frontend/IntercomMessageToPage.md)

Sends an intercom message to the staff of the page.

**Parameter**

*   object : object - Has to contain the property text.
*   text : string - The message you want to send.

````javascript
chayns.intercom.sendMessageToPage({ 
            text: 'Hi this is a message.'
        }).then(function(data){            
            if(data.status == 200)
               chayns.dialog.alert('','thank you');
        });
````

* * *

### <a name="enableDisplayTimeout">chayns.enableDisplayTimeout()</a>

Re-enables the display timeout, so it will turn off after the system display timeout is reached. (If you have used chayns.disableDisplayTimeout() before)

**Supported Platforms**

*   Android
*   iOS

````javascript
chayns.enableDisplayTimeout()
````

* * *

### <a name="disableDisplayTimeout">chayns.disableDisplayTimeout()</a>

Disables the display timeout and keeps the display active. Re-enable it using chayns.enableDisplayTimeout().

**Supported Platforms**

*   Android
*   iOS

````javascript
chayns.disableDisplayTimeout()
````

* * *

### <a name="setSubTapp">chayns.setSubTapp(config)</a>

Creates and updates a new, temporary Tapp.

**Parameter**

*   config : object - Containg the following parameters.
*   tappID : int - ID for the new sub tapp
*   name : string - Name for Title
*   color : string - Color for the navigation
*   colorText - (optional) : string - Colortext for the navigation
*   sortID : int - To sort the Tapp on a specific place on the navigation. -1 sorts the Tapp to first position
*   icon : string - Use FontAwesome or FontTS as icon. Reference: [http://fortawesome.github.io/Font-Awesome/3.2.1/icons/](http://fortawesome.github.io/Font-Awesome/3.2.1/icons/)
*   callbackURL - (optional) : function(result) - After startup it will be checked, if the Tapp should be shown. If no callbackURL is added, the Tapp will removed on the next start
*   url : string - URL of the Tapp
*   buttonName : string - Name for the navigation button

*   isExclusiveView - (optional) : boolean - True for exclusive view. Default: false

*   replaceParent - (optional) : boolean - If this value is true, the executing Tapp will be replaced. After removing the sub Tapp, it will be shown again
*   boldText - (optional) : boolean - To show the navigation text in bold

````javascript
chayns.setSubTapp({
 'tappID': 76543,
 'url': 'http://developers.chayns.net/FrontendSnippets',
 'name': 'Snippets-Subtapp',
 'color': '#ffff00',
 'sortID': 8989,
 'icon': 'fa-plus',
 'buttonName': 'Button',
 'replaceParent': true
});
````

* * *

### <a name="removeSubTapp">chayns.removeSubTapp(config)</a>

Removes a sub Tapp with specified id.

**Parameter**

*   config : object - Contains the following parameters.
*   tappID : int - The id of the subtapp you want to close or remove.
*   close : boolean - Set to true to close the subtapp.
*   remove : boolean - Set to true to remove the subtapp.

````javascript
chayns.removeSubTapp({
 'tappID': 76543,
 'close': true,
 'remove': true
});
````

* * *

### <a name="vibrate">chayns.vibrate(pattern)</a>

This method lets a smartphone vibrate for the given time.

**Supported Platforms**

*   Android
*   iOs

**Parameter**

*   pattern : int[] - Vibration duration in ms. Default is 150ms. If you provide more than one value, the device will stop vibrating for a moment before each interval. Vibration duration is only supported on Android.
*   iOSFeedbackVibration : int - Defines which iOS feedback style should be executed.  
    * SelectionChanged: 1
    * NotificationError: 2
    * NotificationSuccess: 3
    * NotificationWarning: 4
    * Light: 5
    * Medium: 6
    * Heavy: 7
    * Soft: 8
    * Rigid: 9
````javascript
chayns.vibrate([1000, 100, 1000], 5);
````

* * *

### <a name="setHeight">chayns.setHeight(config)</a>

Function to set the height of the iframe.

**Supported Platforms**

*   ChaynsWeb

**Parameter**

*   config : object - Containing the following parameters.
*   height : int - Sets the height of the iframe.
*   growOnly (optional) : boolean - If true, the iframe wont shrink if the content gets less.
*   full (optional) : boolean - Overriding height with the mx height.
*   fullViewport (optional) : boolean - Sets dynamic height.

````javascript
chayns.setHeight({
  'height': 500,
  'growOnly': false
});
````

* * *

### <a name="scrollToY">chayns.scrollToY(position)</a>

This method allows you to scroll vertically to a specific position in a tapp.

**Supported Platforms**

*   ChaynsWeb

**Parameter**

*   position : int - Y-position to scroll to
*   duration : int - duration how long the scrolling should take

````javascript
chayns.scrollToY(200,200);
````

* * *

### <a name="addScrollListener">chayns.addScrollListener(callback, throttle)</a>

Adds a listener for scroll event by user.

**Supported Platforms**

*   ChaynsWeb

**Parameter**

*   callback : function - The function that will get executed on scroll.
*   throttle (Optional) : int - Event will be fired all (default 200) ms only.

````javascript
chayns.addScrollListener(console.log);
````

* * *

### <a name="setScreenOrientation">chayns.setScreenOrientation(orientation)</a>

Sets the orientation of the screen.

**Supported Platforms**

*   Android
*   iOS

**Parameter**

*   orientation : int - Default: 0, Portrait: 1, Landscape: 2

````javascript
chayns.setScreenOrientation(2)
````

* * *

### <a name="findSite">chayns.findSite(name, skip, take)</a>

This method allows you to search for chayns sites by name. It will return an array containing site objects.

**Parameter**

*   name : string - The name or a part of the name of the site you are looking for.
*   skip (optional) : int - Skips the specified number of the first results.
*   take (otpional) : int - The max number of results you want to get.

**Result**

*   appstoreName : string
*   facebookId : string
*   siteId : string
*   locationId : int

````javascript
chayns.findSite('Tobit.Software', 0, 5).then(console.log);
````

* * *

### <a name="findPerson">chayns.findPerson(name, skip, take)</a>

This method allows you to search for chayns users by name. It will return an array containing user objects.

**Parameter**

*   name : string - The name or a part of the name of the user you are looking for.
*   skip (optional) : int - Skips the specified number of the first results.
*   take (otpional) : int - The max number of results you want to get.

**Result**

*   currentLocationId : int
*   facebookId : string
*   lastLoginTime : string
*   name : string
*   personId : string
*   userId : int

````javascript
chayns.findPerson('Thomas Tobit', 0, 5).then(console.log);
````

* * *

### <a name="getLastPushNotification">chayns.getLastPushNotification()</a>

This method gives you information about the last push notifications.

**Supported Platforms**

*   Android
*   iOS

````javascript
chayns.getLastPushNotification().then(console.log);
````

* * *

### <a name="getWebviewOptions">chayns.getWebviewOptions()</a>

This method gives you information about the web view.

**Supported Platforms**

*   Android
*   iOS

````javascript
chayns.getWebviewOptions().then(console.log);
````
