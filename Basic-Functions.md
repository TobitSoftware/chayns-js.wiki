To implement dynamic content or to use function like a login or native smartphone functions, you can use the JavaScript Library. With the binding of the JavaScript file, you will be able to get access to several chayns® functions. This list contains basic chayns functions.

### Table of Contents

*   [chayns.login(parameters)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsloginparameters---snippet)
*   [chayns.setAccessTokenChange(silentLogin, callback)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynssetAccessTokenChange--snippet)
*   [chayns.logout(logoutType)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynslogout)
*   [chayns.setAdminSwitchCallback(callback)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynssetadminswitchcallback)
*   [chayns.getUser(config)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#getUser)
*   [chayns.getUacGroups(siteId, updateCache)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#getUacGroups)
*   [chayns.startInteractionIdentification(config)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#startInteractionIdentification)
*   [chayns.stopInteractionIdentification()](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#stopInteractionIdentification)
*   [chayns.allowRefreshScroll()](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#allowRefreshScroll)
*   [chayns.disallowRefreshScroll()](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#disallowRefreshScroll)
*   [chayns.showTitleImage()](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#showTitleImage)
*   [chayns.hideTitleImage()](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#hideTitleImage)
*   [chayns.setOnActivateCallback(callback)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#setOnActivateCallback)
*   [chayns.setNetworkChangeCallback(callback, ongoing)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#setNetworkChangeCallback)
*   [chayns.setNfcCallback(callback, ongoing)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#setNfcCallback)
*   [chayns.removeNfcCallback()](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#removeNfcCallback)
*   [chayns.startNfcDetection(callback, interval, vibrate)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#startNfcDetection)
*   [chayns.stopNfcDetection()](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#stopNfcDetection)
*   [chayns.scanQRCode()](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#scanQRCode)
*   [chayns.createQRCode(text)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#createQRCode)
*   [chayns.showFinetradingQRCode()](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#showFinetradingQRCode)
*   [chayns.selectTapp(tapp, parameter)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#selectTapp)
*   [chayns.openUrl(config)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#openUrl)
*   [chayns.closeUrl()](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#closeUrl)
*   [chayns.openUrlInBrowser(url)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#openUrlInBrowser)
*   [chayns.getGeoLocation()](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#getGeoLocation)
*   [chayns.getLocationBeacons(forceReload)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#getLocationBeacons)
*   [chayns.getBeaconHistory(subNumber)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#getBeaconHistory)
*   [chayns.share(config)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#share)
*   [chayns.getBaseColor(color, colorMode)](#getBaseColor)
*   [chayns.getSchemeColor(saturation, color)](#getSchemeColor)
*   [chayns.getWindowMetrics()](#getWindowMetrics)
*   [chayns.getAvailableSharingServices()](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#getAvailableSharingServices)
*   [chayns.intercom.sendMessageToUser(userId, config)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#sendMessageToUser)
*   [chayns.intercom.sendMessageToGroup(groupId, config)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#sendMessageToGroup)
*   [chayns.intercom.sendMessageToPage(config)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#sendMessageToPage)
*   [chayns.navigateBack()](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#navigateBack)
*   [chayns.updateNavigation(tappId, config)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#updateNavigation)
*   [chayns.enableDisplayTimeout()](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#enableDisplayTimeout)
*   [chayns.disableDisplayTimeout()](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#disableDisplayTimeout)
*   [chayns.setSpeechToText(title, callback)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#setSpeechToText)
*   [chayns.createTappShortcut(name, imageUrl)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#createTappShortcut)
*   [chayns.setSubTapp(config)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#setSubTapp)
*   [chayns.removeSubTapp(config)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#removeSubTapp)
*   [chayns.vibrate(ms)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#vibrate)
*   [chayns.setHeight(config)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#setHeight)
*   [chayns.scrollToY(position)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#scrollToY)
*   [chayns.addToWallet(passbook)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#addToWallet)
*   [chayns.passKit.getInstalled()](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#getInstalled)
*   [chayns.passKit.isInstalled(identifier)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#isInstalled)
*   [chayns.addScrollListener(callback, throttle)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#addScrollListener)
*   [chayns.setScreenOrientation(orientation)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#setScreenOrientation)
*   [chayns.findSite(name, skip, take)](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#findSite)

**All functions listed below are supported on Android, iOS and in the chaynsWeb, if not mentioned separately.**

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsloginparameters---snippet)<a name="user-content-login">chayns.login(parameters)</a> - [Snippet](https://github.com/TobitSoftware/chayns-snippets/blob/master/Frontend/Login.md)

This method will show a login dialog where the user has the opportunity to log in. After a successful login, the tapp will perform a reload by default. Check our snippet for a solution without reloading. 

**Parameter**

*   parameters : string[] - The parameters that will be passed to the chayns.env after logging in (use chayns.env.parameters).

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">login</span>([<span class="pl-s"><span class="pl-pds">"</span>parameter=append<span class="pl-pds">"</span></span>]);</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynssetAccessTokenChange---snippet)<a name="user-content-setAccessTokenChange">chayns.setAccessTokenChange(silentLogin, callback)</a> - [Snippet](https://github.com/TobitSoftware/chayns-snippets/blob/master/Frontend/Login.md)

This method will prevent reloading and sets a callback after a login. Check our snippet for a solution without reloading. 

**Parameter**

*   silentLogin: bool - Defines if the page will be reloaded after a successful login.
*   callback: function - The function which will be called after a successful login.

```javascript
  chayns.setAccessTokenChange(true, function() {   
    console.log('login successful');        
  });
```

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynslogout)<a name="user-content-logout">chayns.logout(logoutType)</a>

This method will prevent reloading and sets a callback after switching the admin mode. 

**Parameter**

*   logoutType : int - The type to logout. chayns.logoutType contains the different formats and it specific values.

```javascript
  chayns.logout(chayns.logoutType.FORCE);
```

* * *
### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynssetadminswitchcallback)<a name="user-content-setAdminSwitchCallback">chayns.setAdminSwitchCallback(callback)</a>

This method will prevent reloading and sets a callback after switching the admin mode. 

**Parameter**

*   callback : object - Has to contain one of the following parameters.

**callback parameter**

*   mode : int - The id of the new mode.

```javascript
  chayns.setAdminSwitchCallback(function(data) {   
    console.log('mode switched', data);        
  });
```

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsgetuserconfig)<a name="user-content-getUser">chayns.getUser(config)</a>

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

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">getUser</span>({
  <span class="pl-s"><span class="pl-pds">'</span>userId<span class="pl-pds">'</span></span><span class="pl-k">:</span> <span class="pl-smi">chayns</span>.<span class="pl-smi">env</span>.<span class="pl-smi">user</span>.<span class="pl-c1">id</span>
}).<span class="pl-en">then</span>(<span class="pl-k">function</span>(<span class="pl-smi">result</span>) {
  <span class="pl-en">console</span>.<span class="pl-c1">log</span>(result);
});</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsgetuacgroupssiteid-updatecache)<a name="user-content-getUacGroups">chayns.getUacGroups(siteId, updateCache)</a>

This method returns all custom UAC groups of a location in an array.

**Parameter**

*   siteId : string - Use chayns.env.site.id.
*   updateCache (optional) : boolean - If true, the cache will be cleared.

**Result**

*   groups : object[] - Contains all custom groups with the following properties.
*   id : int - The identifier of a group.
*   name : string - The internal name of a group.
*   showName : string - The public name of a group.

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">getUacGroups</span>(<span class="pl-smi">chayns</span>.<span class="pl-smi">env</span>.<span class="pl-smi">site</span>.<span class="pl-c1">id</span>, <span class="pl-c1">false</span>).<span class="pl-en">then</span>(<span class="pl-k">function</span>(<span class="pl-smi">result</span>) {
  <span class="pl-en">console</span>.<span class="pl-c1">log</span>(result);
});</pre>

</div>

* * *

### <a name="startInteractionIdentification">chayns.startInteractionIdentification(config)</a>
Shows a progress bar that expires after a specified amount of time. It's timer resets on user interaction. After expiring, a callback will be executed.

**Supported Platforms**
* [dface®](https://github.com/TobitSoftware/chayns-js/wiki/Environmental-Variables#App)
* Android

**Parameter**
* config : object - Containing the following parameters.
* duration : int - Time in ms. The duration until expiration.
* delay (optional) : int - Time in ms. Delay of the callback.
* callback : function - Will be called on expiration.
* resetOnInteraction (optional) : boolean - Default true. If false the timer won't reset.
* foregroundColor : string - Hex value of the color of the progress bar.
* backgroundColor (optional) : string - Default "#000". Hex value.


```JavaScript
chayns.startInteractionIdentification({
  "duration": 10000,
  "foregroundColor": "#1abc9c",
  "backgroundColor": "#FFFFFF",
  "callback": chayns.dialog.alert(null, 'The timer was resetted')
});
```

***

### <a name="stopInteractionIdentification">chayns.stopInteractionIdentification()</a>
Hides and disables the progress bar activated using chayns.startInteractionIdentification().

**Supported Platforms**
* [dface®](https://github.com/TobitSoftware/chayns-js/wiki/Environmental-Variables#App)
* Android

```JavaScript
chayns.stopInteractionIdentification();
```
***

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsallowrefreshscroll)<a name="user-content-allowRefreshScroll">chayns.allowRefreshScroll()</a>

Enables pull down to refresh, if disabled using chayns.disallowRefreshScroll().

**Supported Platforms**

*   Android
*   iOS
*   myChaynsApp

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">allowRefreshScroll</span>();</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsdisallowrefreshscroll)<a name="user-content-disallowRefreshScroll">chayns.disallowRefreshScroll()</a>

Disables pull down to refresh. Re-enable it using chayns.allowRefreshScroll().

**Supported Platforms**

*   Android
*   iOS
*   myChaynsApp

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">disallowRefreshScroll</span>();</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsshowtitleimage)<a name="user-content-showTitleImage">chayns.showTitleImage()</a>

Shows the title image in Apps, if hidden using chayns.hideTitleImage().

**Supported Platforms**

*   Android
*   iOS

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">showTitleImage</span>();</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynshidetitleimage)<a name="user-content-hideTitleImage">chayns.hideTitleImage()</a>

Hides the title image in Apps. Unhide it using chayns.showTitleImage().

**Supported Platforms**

*   Android
*   iOS

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">hideTitleImage</span>();</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynssetonactivatecallbackcallback)<a name="user-content-setOnActivateCallback">chayns.setOnActivateCallback(callback)</a>

This method will let you execute a callback, when the tapp gets displayed or hidden. It returns an int value that lets you specify the event.

**Supported Platforms**

*   Android
*   iOS

**Parameter**

*   callback : function - Will be executed if the tapp gets displayed or hidden.

**Result**

*   tappEvent : int - Values: Displayed(0), Hidden(1)

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">setOnActivateCallback</span>(<span class="pl-k">function</span>(<span class="pl-smi">result</span>) {
  <span class="pl-k">if</span> (<span class="pl-smi">result</span>.<span class="pl-smi">retVal</span>.<span class="pl-smi">tappEvent</span> <span class="pl-k">===</span> <span class="pl-smi">chayns</span>.<span class="pl-smi">tappEvent</span>.<span class="pl-c1">ON_SHOW</span>) {
    <span class="pl-smi">chayns</span>.<span class="pl-smi">dialog</span>.<span class="pl-c1">alert</span>(<span class="pl-s"><span class="pl-pds">'</span><span class="pl-pds">'</span></span>, <span class="pl-s"><span class="pl-pds">'</span>The Tapp is now displayed.<span class="pl-pds">'</span></span>);
  } <span class="pl-k">else</span> <span class="pl-k">if</span> (<span class="pl-smi">result</span>.<span class="pl-smi">retVal</span>.<span class="pl-smi">tappEvent</span> <span class="pl-k">===</span> <span class="pl-smi">chayns</span>.<span class="pl-smi">tappEvent</span>.<span class="pl-c1">ON_HIDE</span>) {
    <span class="pl-smi">chayns</span>.<span class="pl-smi">dialog</span>.<span class="pl-c1">alert</span>(<span class="pl-s"><span class="pl-pds">'</span><span class="pl-pds">'</span></span>, <span class="pl-s"><span class="pl-pds">'</span>The Tapp is no longer displayed.<span class="pl-pds">'</span></span>);
  }
});</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynssetnetworkchangecallbackcallback-ongoing)<a name="user-content-setNetworkChangeCallback">chayns.setNetworkChangeCallback(callback, ongoing)</a>

This method allows you to watch the current network type and especially whether the user is connected to the internet. If ongoing is true, this will happen continuously. See chayns.networkType for the different result values.

**Supported Platforms**

*   Android
*   iOS

**Parameter**

*   callback : function - Will be executed if the tapp gets displayed or hidden.
*   ongoing : boolean - Will continuously return the network type and online status.

**Result**

*   isConnected : boolean - Values: Connected(1), Disconnected(0)
*   type : int - Values: No_Network(0), Network(1 to 17)

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">setNetworkChangeCallback</span>(<span class="pl-k">function</span>(<span class="pl-smi">result</span>) {
  <span class="pl-k">if</span> (<span class="pl-smi">result</span>.<span class="pl-smi">isConnected</span> <span class="pl-k">===</span> <span class="pl-c1">false</span>) {
    <span class="pl-smi">chayns</span>.<span class="pl-smi">dialog</span>.<span class="pl-c1">alert</span>(<span class="pl-s"><span class="pl-pds">'</span><span class="pl-pds">'</span></span>, <span class="pl-s"><span class="pl-pds">'</span>There is no network connection!<span class="pl-pds">'</span></span>);
  }
}, <span class="pl-c1">true</span>);</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynssetnfccallbackcallback-ongoing)<a name="user-content-setNfcCallback">chayns.setNfcCallback(callback, ongoing)</a>

Sets a callback function, that will be called when a NFC device or card is getting in contact to the smartphone.

**Supported Platforms**

*   Android
*   myChaynsApp

**Parameter**

*   callback : function(result) - Will be executed on nfc detection. It returns the detected id.

**Result**

*   isConnected : boolean - Values: Connected(1), Disconnected(0)
*   type : int - Values: No_Network(0), Network(1 to 17)

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">setNfcCallback</span>(<span class="pl-k">function</span>(<span class="pl-smi">result</span>) {
  <span class="pl-smi">chayns</span>.<span class="pl-smi">dialog</span>.<span class="pl-c1">alert</span>(result);
});</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsremovenfccallback)<a name="user-content-removeNfcCallback">chayns.removeNfcCallback()</a>

Removes the callback for NFC.

**Supported Platforms**

*   Android
*   myChaynsApp

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">removeNfcCallback</span>();</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsstartnfcdetectioncallback-interval-vibrate---snippet)<a name="user-content-startNfcDetection">chayns.startNfcDetection(callback, interval, vibrate)</a> - [Snippet](https://github.com/TobitSoftware/chayns-snippets/blob/master/Frontend/NfcDetection.md)

This function actively scans for NFC Cards. It gives a callback every interval to show the actual status. So it is possible to get feedback about and how long the nfc device/card is on contact.

**Supported Platforms**

*   Android
*   myChaynsApp

**Parameter**

*   callback : function - The function that should be executed.
*   interval : int - Sets the interval for checking for NFC.
*   vibrate : boolean - Set to true if the device should vibrate on change.

**Result**

*   connected : boolean - Is NFCcard connected to your device
*   rfid : string - Rfid code with 14 digits

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">startNfcDetection</span>(<span class="pl-k">function</span>(<span class="pl-smi">result</span>) {
  <span class="pl-smi">chayns</span>.<span class="pl-smi">dialog</span>.<span class="pl-c1">alert</span>(<span class="pl-c1">null</span>, result);
}, <span class="pl-c1">100</span>, <span class="pl-c1">true</span>);</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsstopnfcdetection)<a name="user-content-stopNfcDetection">chayns.stopNfcDetection()</a>

This function stops the NFC detection

**Supported Platforms**

*   Android
*   myChaynsApp

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">stopNfcDetection</span>();</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsscanqrcode)<a name="user-content-scanQRCode">chayns.scanQRCode()</a>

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

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynscreateqrcodetext)<a name="user-content-createQRCode">chayns.createQRCode(text)</a>

Creates a QR code from a string that, for example, contains an URL to your website. In the web version it returns the Url to the generated image and in the apps the result will be a base64 encoded string-image.

**Parameter**
* text : string - The text to generate as qr code.

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">createQRCode</span>(<span class="pl-s"><span class="pl-pds">'</span>www.tobit.software<span class="pl-pds">'</span></span>).<span class="pl-en">then</span>(<span class="pl-k">function</span>(<span class="pl-smi">result</span>) {
  <span class="pl-smi">chayns</span>.<span class="pl-smi">dialog</span>.<span class="pl-c1">alert</span>(<span class="pl-c1">null</span>, result);
});</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsshowfinetradingqrcode)<a name="user-content-showFinetradingQRCode">chayns.showFinetradingQRCode()</a>

Shows a QR code that represents the user account. In the web version the user will be forwarded to his account.

**Supported Platforms**

*   Android
*   iOS
*   myChaynsApp

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">showFinetradingQRCode</span>();</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsselecttapptapp-parameter)<a name="user-content-selectTapp">chayns.selectTapp(tapp, parameter)</a>

App switches to another Tapp.

**Parameter**

*   tapp : object - The id, internalName, showName or position of the tapp to switch to.
*   parameter (optional) : string - Parameters that will be passed to the new tapp.

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">selectTapp</span>({
  <span class="pl-s"><span class="pl-pds">'</span>showName<span class="pl-pds">'</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>Welcome!<span class="pl-pds">'</span></span>
}, <span class="pl-s"><span class="pl-pds">"</span>parameter=set<span class="pl-pds">"</span></span>);</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsopenurlconfig)<a name="user-content-openUrl">chayns.openUrl(config)</a>

Opens an URL in the chayns environment.

**Parameter**

*   config : object - Containing the following parameters.
*   url : string - The URL of the website.
*   title - (optional) : string - The title that will be showed on the top of the content of the Url.
*   exclusiveView - (optional) : boolean - View without bars.
*   darkenBackground - (optional/ only web) : boolean - Defines wether the background should be dark or not.
*   fullSize - (optional/ only web) : boolean - Defines wether the Url should be opened in an full size or not.
*   width - (optional/ only web) : number - Width of the opened window.

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">openUrl</span>({
  url<span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>https://en.tobit.software/chayns?tappId=1<span class="pl-pds">'</span></span>
});</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynscloseurl)<a name="user-content-closeUrl">chayns.closeUrl()</a>

This method allows you to close an url that was opened by openUrl().

**Supported Platforms**

*   Android
*   iOS

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">closeUrl</span>();</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsopenurlinbrowserurl)<a name="user-content-openUrlInBrowser">chayns.openUrlInBrowser(url)</a>

Opens a URL in the default browser.

**Parameter**

*   url : string - The url of the resource to open.

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">openUrlInBrowser</span>(<span class="pl-s"><span class="pl-pds">'</span>https://tobit.software/<span class="pl-pds">'</span></span>);</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsgetgeolocation)<a name="user-content-getGeoLocation">chayns.getGeoLocation()</a>

This method determines your location. If you want to track a route, just execute the function in intervals.

**Result**

*   longitude : double - The longitude of the current position.
*   latitude : double - The latitude of the crrent position.

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">getGeoLocation</span>().<span class="pl-en">then</span>(<span class="pl-k">function</span>(<span class="pl-smi">result</span>) {
  <span class="pl-smi">chayns</span>.<span class="pl-smi">dialog</span>.<span class="pl-c1">alert</span>(<span class="pl-c1">null</span>, <span class="pl-c1">JSON</span>.<span class="pl-en">stringify</span>(result));
});</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsgetlocationbeaconsforcereload)<a name="user-content-getLocationBeacons">chayns.getLocationBeacons(forceReload)</a>

Returns an array that contains all beacons that are registered to the current location.

**Supported Platforms**

*   Android
*   iOS

**Parameter**

*   forceReload : string - If true, the beacons will be refreshed for every use of this function, otherwise they will be loaded from cache.

**Result**

*   id : int - The longitude of the current position.
*   pushMessage : string -
*   latitude : double - The latitude of the beacons position.
*   longitude : double - The longitude of the beacons position.

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">getLocationBeacons</span>(<span class="pl-c1">true</span>).<span class="pl-en">then</span>(<span class="pl-k">function</span>(<span class="pl-smi">result</span>) {
  <span class="pl-smi">chayns</span>.<span class="pl-smi">dialog</span>.<span class="pl-c1">alert</span>(<span class="pl-c1">null</span>, <span class="pl-c1">JSON</span>.<span class="pl-en">stringify</span>(result));
});</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsgetbeaconhistorysubnumber)<a name="user-content-getBeaconHistory">chayns.getBeaconHistory(subNumber)</a>

Returns the history of visited beacons in an array. If subNumber is set, this method returns beacons with the given subNumber only.

**Supported Platforms**

*   Android
*   iOS

**Parameter**

*   subNumber (optional) : int - SubNumber to get beacon history for specific beacons.

**Result**

*   id : int - The longitude of the current position.
*   timestamp : timestamp - The time the beacon was visited.

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">getBeaconHistory</span>(<span class="pl-c1">6</span>).<span class="pl-en">then</span>(<span class="pl-k">function</span>(<span class="pl-smi">result</span>) {
  <span class="pl-smi">chayns</span>.<span class="pl-smi">dialog</span>.<span class="pl-c1">alert</span>(<span class="pl-c1">null</span>, <span class="pl-c1">JSON</span>.<span class="pl-en">stringify</span>(result));
});</pre>

</div>

* * *

### <a name="getBaseColor">chayns.getBaseColor(color, colorMode)</a>
Returns the background color of the current chayns color scheme.

**Parameter**
* color (optional) : string - Hex value. The color you want to get its chayns® base color of. (Default = current chayns color)
* colorMode (optional) : int - Determines the color mode of which you want to get the color. (Default = 0)

**Result**
* Color : string - The calculated color code.

```JavaScript
console.log(chayns.getBaseColor('#12ff78', 0));
```

***

### <a name="getSchemeColor">chayns.getSchemeColor()</a>
Returns the color of the current chayns color scheme.

**Parameter**
* saturation (optional) : int - The saturation in which you want to get the color. (Default = current chayns color)
* color (optional) : int/string - The color you want to get its chayns® base color of. Hex value or color scheme number (1-19). (Default = current chayns color)

**Result**
* Color : string - The calculated color code.

```JavaScript
console.log(chayns.getSchemeColor(10, 5));
```
***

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

```JavaScript
chayns.getWindowMetrics().then(function(data){console.log(data)})
```

***

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsshareconfig---snippet)<a name="user-content-share">chayns.share(config)</a> - [Snippet](https://github.com/TobitSoftware/chayns-snippets/blob/master/Frontend/ShareByEmail.md)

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

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">getAvailableSharingServices</span>().<span class="pl-en">then</span>(<span class="pl-k">function</span>(<span class="pl-smi">result</span>) { 
  <span class="pl-smi">chayns</span>.<span class="pl-en">share</span>({
    title<span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>Title<span class="pl-pds">'</span></span>,
    text<span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>Text<span class="pl-pds">'</span></span>,
    imageUrl<span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>https://chayns.tobit.com/storage/60038-22141/Images/icon-57.png<span class="pl-pds">'</span></span>,
    sharingApp<span class="pl-k">:</span> <span class="pl-smi">result</span>.<span class="pl-smi">retVal</span>.<span class="pl-smi">availableSharingApps</span>[<span class="pl-c1">0</span>]
  });
});</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsgetavailablesharingservices)<a name="user-content-getAvailableSharingServices">chayns.getAvailableSharingServices()</a>

This method returns a list of installed share/social media apps.

**Supported Platforms**

*   Android
*   iOS

**Result**

*   availableSharingApps : int[] - An array containing internal ids for different sharing apps.

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">getAvailableSharingServices</span>().<span class="pl-en">then</span>(<span class="pl-k">function</span>(<span class="pl-smi">result</span>) {
  <span class="pl-smi">chayns</span>.<span class="pl-smi">dialog</span>.<span class="pl-c1">alert</span>(<span class="pl-c1">null</span>, <span class="pl-c1">JSON</span>.<span class="pl-en">stringify</span>(result));
});</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsintercomsendmessagetouseruserid-config---snippet)<a name="user-content-sendMessageToUser">chayns.intercom.sendMessageToUser(userId, config)</a> - [Snippet](https://github.com/TobitSoftware/chayns-snippets/blob/master/Frontend/IntercomMessageToUser.md)

Sends an intercom message to the user that belongs to the ID.

**Parameter**

*   userId : string - The id of the user you want to contact.
*   object : object - Has to contain the property text.
*   text : string - The message you want to send.

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-smi">intercom</span>.<span class="pl-en">sendMessageToUser</span>(<span class="pl-smi">chayns</span>.<span class="pl-smi">env</span>.<span class="pl-smi">user</span>.<span class="pl-c1">id</span>, {
  text<span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>Hi this is a message.<span class="pl-pds">'</span></span>
}).<span class="pl-en">then</span>(<span class="pl-k">function</span>(<span class="pl-smi">data</span>){            
   <span class="pl-k">if</span>(<span class="pl-smi">data</span>.<span class="pl-c1">status</span> <span class="pl-k">==</span> <span class="pl-c1">200</span>)
       <span class="pl-smi">chayns</span>.<span class="pl-smi">dialog</span>.<span class="pl-c1">alert</span>(<span class="pl-s"><span class="pl-pds">'</span><span class="pl-pds">'</span></span>,<span class="pl-s"><span class="pl-pds">'</span>thank you<span class="pl-pds">'</span></span>);
});</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsintercomsendmessagetogroupgroupid-config)<a name="user-content-sendMessageToGroup">chayns.intercom.sendMessageToGroup(groupId, config)</a>

Sends an intercom message to the user that belongs to the ID.

**Parameter**

*   groupId : string - The id of a group of the current site.
*   object : object - Has to contain the property text.
*   text : string - The message you want to send.

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-smi">intercom</span>.<span class="pl-en">sendMessageToGroup</span>(<span class="pl-c1">1</span>, text<span class="pl-k">:</span> { <span class="pl-c"><span class="pl-c">//</span>groupId 1 = chayns manager</span>
  <span class="pl-s"><span class="pl-pds">'</span>Hi this is a message.<span class="pl-pds">'</span></span>
}).<span class="pl-en">then</span>(<span class="pl-k">function</span>(<span class="pl-smi">data</span>){            
   <span class="pl-k">if</span>(<span class="pl-smi">data</span>.<span class="pl-c1">status</span> <span class="pl-k">==</span> <span class="pl-c1">200</span>)
       <span class="pl-smi">chayns</span>.<span class="pl-smi">dialog</span>.<span class="pl-c1">alert</span>(<span class="pl-s"><span class="pl-pds">'</span><span class="pl-pds">'</span></span>,<span class="pl-s"><span class="pl-pds">'</span>thank you<span class="pl-pds">'</span></span>);
});</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsintercomsendmessagetopageconfig---snippet)<a name="user-content-sendMessageToPage">chayns.intercom.sendMessageToPage(config)</a> - [Snippet](https://github.com/TobitSoftware/chayns-snippets/blob/master/Frontend/IntercomMessageToPage.md)

Sends an intercom message to the staff of the page.

**Parameter**

*   object : object - Has to contain the property text.
*   text : string - The message you want to send.

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-smi">intercom</span>.<span class="pl-en">sendMessageToPage</span>({ 
            text<span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>Hi this is a message.<span class="pl-pds">'</span></span>
        }).<span class="pl-en">then</span>(<span class="pl-k">function</span>(<span class="pl-smi">data</span>){            
            <span class="pl-k">if</span>(<span class="pl-smi">data</span>.<span class="pl-c1">status</span> <span class="pl-k">==</span> <span class="pl-c1">200</span>)
               <span class="pl-smi">chayns</span>.<span class="pl-smi">dialog</span>.<span class="pl-c1">alert</span>(<span class="pl-s"><span class="pl-pds">'</span><span class="pl-pds">'</span></span>,<span class="pl-s"><span class="pl-pds">'</span>thank you<span class="pl-pds">'</span></span>);
        });</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsnavigateback)<a name="user-content-navigateBack">chayns.navigateBack()</a>

This function navigates you to the previous site.

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">navigateBack</span>();</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsupdatenavigationtappid-config)<a name="user-content-updateNavigation">chayns.updateNavigation(tappId, config)</a>

This method allows you to update the navigation menu. If new Tapps were added, they will appear in the menu. If tappId is set, you may also switch to a specific Tapp after the refresh.

**Parameter**

*   tappId - (optional) : int - Switches to the given Tapp after refreshing the navigation.
*   config - (optional) : object - Contains the following parameters.
*   stateOnly - (optional) : boolean - Only refreshs special tapps. Default: false
*   updateTapp - (optional) : boolean - If false this method wont refresh the site after updating the navigation. Default: true.

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">updateNavigation</span>(<span class="pl-c1">1</span>, {
  <span class="pl-s"><span class="pl-pds">'</span>stateOnly<span class="pl-pds">'</span></span><span class="pl-k">:</span> <span class="pl-c1">false</span>, 
  <span class="pl-s"><span class="pl-pds">'</span>updateTapp<span class="pl-pds">'</span></span><span class="pl-k">:</span> <span class="pl-c1">true</span> 
});</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsenabledisplaytimeout)<a name="user-content-enableDisplayTimeout">chayns.enableDisplayTimeout()</a>

Re-enables the display timeout, so it will turn off after the system display timeout is reached. (If you have used chayns.disableDisplayTimeout() before)

**Supported Platforms**

*   Android
*   iOS

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">enableDisplayTimeout</span>()</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsdisabledisplaytimeout)<a name="user-content-disableDisplayTimeout">chayns.disableDisplayTimeout()</a>

Disables the display timeout and keeps the display active. Re-enable it using chayns.enableDisplayTimeout().

**Supported Platforms**

*   Android
*   iOS

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">disableDisplayTimeout</span>()</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynssetspeechtotexttitle-callback)<a name="user-content-setSpeechToText">chayns.setSpeechToText(title, callback)</a>

Starts the voice-recognition. Returns the spoken language and a list of recognized sentences or words.

**Supported Platforms**

*   Android

**Parameter**

*   title (optional) : string - Title for the speech-to-text dialog.
*   callback : function - Returns the spoken language and a list of recognized sentences or words.

**Result**

*   languageCode : string - The language code of the recognized words.
*   string[]: text - The recognized words/text.

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">setSpeechToText</span>(<span class="pl-s"><span class="pl-pds">'</span><span class="pl-pds">'</span></span>, <span class="pl-k">function</span>(<span class="pl-smi">result</span>) {
 <span class="pl-smi">chayns</span>.<span class="pl-smi">dialog</span>.<span class="pl-c1">alert</span>(<span class="pl-s"><span class="pl-pds">'</span><span class="pl-pds">'</span></span>, <span class="pl-s"><span class="pl-pds">'</span>Did you say: <span class="pl-pds">'</span></span> <span class="pl-k">+</span> <span class="pl-smi">result</span>.<span class="pl-c1">text</span>[<span class="pl-c1">0</span>] <span class="pl-k">+</span> <span class="pl-s"><span class="pl-pds">'</span> ?<span class="pl-pds">'</span></span>);
});</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynscreatetappshortcutname-imageurl)<a name="user-content-createTappShortcut">chayns.createTappShortcut(name, imageUrl)</a>

Creates a shortcut for the Tapp on the home screen.

**Supported Platforms**

*   Android
*   iOS

**Parameter**

*   name : string - Name for the shortcut.
*   imageUrl : string - URL for an image as shortcut icon.

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">createTappShortcut</span>(<span class="pl-s"><span class="pl-pds">'</span>Tapp-Name<span class="pl-pds">'</span></span>, <span class="pl-s"><span class="pl-pds">'</span>https://chayns.tobit.com/storage/60038-22141/Images/icon-57.png<span class="pl-pds">'</span></span>);</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynssetsubtappconfig)<a name="user-content-setSubTapp">chayns.setSubTapp(config)</a>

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

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">setSubTapp</span>({
 <span class="pl-s"><span class="pl-pds">'</span>tappID<span class="pl-pds">'</span></span><span class="pl-k">:</span> <span class="pl-c1">76543</span>,
 <span class="pl-s"><span class="pl-pds">'</span>url<span class="pl-pds">'</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>http://developers.chayns.net/FrontendSnippets<span class="pl-pds">'</span></span>,
 <span class="pl-s"><span class="pl-pds">'</span>name<span class="pl-pds">'</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>Snippets-Subtapp<span class="pl-pds">'</span></span>,
 <span class="pl-s"><span class="pl-pds">'</span>color<span class="pl-pds">'</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>#ffff00<span class="pl-pds">'</span></span>,
 <span class="pl-s"><span class="pl-pds">'</span>sortID<span class="pl-pds">'</span></span><span class="pl-k">:</span> <span class="pl-c1">8989</span>,
 <span class="pl-s"><span class="pl-pds">'</span>icon<span class="pl-pds">'</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>fa-plus<span class="pl-pds">'</span></span>,
 <span class="pl-s"><span class="pl-pds">'</span>buttonName<span class="pl-pds">'</span></span><span class="pl-k">:</span> <span class="pl-s"><span class="pl-pds">'</span>Button<span class="pl-pds">'</span></span>,
 <span class="pl-s"><span class="pl-pds">'</span>replaceParent<span class="pl-pds">'</span></span><span class="pl-k">:</span> <span class="pl-c1">true</span>
});</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsremovesubtappconfig)<a name="user-content-removeSubTapp">chayns.removeSubTapp(config)</a>

Removes a sub Tapp with specified id.

**Parameter**

*   config : object - Contains the following parameters.
*   tappID : int - The id of the subtapp you want to close or remove.
*   close : boolean - Set to true to close the subtapp.
*   remove : boolean - Set to true to remove the subtapp.

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">removeSubTapp</span>({
 <span class="pl-s"><span class="pl-pds">'</span>tappID<span class="pl-pds">'</span></span><span class="pl-k">:</span> <span class="pl-c1">76543</span>,
 <span class="pl-s"><span class="pl-pds">'</span>close<span class="pl-pds">'</span></span><span class="pl-k">:</span> <span class="pl-c1">true</span>,
 <span class="pl-s"><span class="pl-pds">'</span>remove<span class="pl-pds">'</span></span><span class="pl-k">:</span> <span class="pl-c1">true</span>
});</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsvibratems)<a name="user-content-vibrate">chayns.vibrate(ms)</a>

This method lets a snmartphone vibrate for the given time.

**Supported Platforms**

*   Android
*   iOs

**Parameter**

*   ms : int[] - Vibration duration in ms. Default is 150ms. If you provide more than one value, the device will stop vibrating for a moment before each interval. Vibration duration is only supported on Android.

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">vibrate</span>([<span class="pl-c1">1000</span>, <span class="pl-c1">100</span>, <span class="pl-c1">1000</span>]);</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynssetheightconfig)<a name="user-content-setHeight">chayns.setHeight(config)</a>

Function to set the height of the iframe.

**Supported Platforms**

*   ChaynsWeb

**Parameter**

*   config : object - Containing the following parameters.
*   height : int - Sets the height of the iframe.
*   growOnly (optional) : boolean - If true, the iframe wont shrink if the content gets less.
*   full (optional) : boolean - Overriding height with the mx height.
*   fullViewport (optional) : boolean - Sets dynamic height.

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">setHeight</span>({
  <span class="pl-s"><span class="pl-pds">'</span>height<span class="pl-pds">'</span></span><span class="pl-k">:</span> <span class="pl-c1">500</span>,
  <span class="pl-s"><span class="pl-pds">'</span>growOnly<span class="pl-pds">'</span></span><span class="pl-k">:</span> <span class="pl-c1">false</span>
});</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsscrolltoyposition)<a name="user-content-scrollToY">chayns.scrollToY(position)</a>

This method allows you to scroll vertically to a specific position in a tapp.

**Supported Platforms**

*   ChaynsWeb

**Parameter**

*   position : int - Y-position to scroll to
*   duration : int - duration how long the scrolling should take

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">scrollToY</span>(<span class="pl-c1">200</span>,<span class="pl-c1">200</span>);</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsaddtowalletpassbook)<a name="user-content-addToWallet">chayns.addToWallet(passbook)</a>

Adds a passbook to the iOS wallet.

**Supported Platforms**

*   iOS

**Parameter**

*   passbook : file - A .pkpass file. For how to generate a .pkpass file, take a look at [this page](https://www.passsource.com/).

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">addToWallet</span>(<span class="pl-s"><span class="pl-pds">'</span>url-to-the-.pkpass<span class="pl-pds">'</span></span>);</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynspasskitgetinstalled)<a name="user-content-getInstalled">chayns.passKit.getInstalled()</a>

Shows all passbooks installed for the app.

**Supported Platforms**

*   iOS

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-smi">passKit</span>.<span class="pl-en">getInstalled</span>().<span class="pl-en">then</span>(<span class="pl-k">function</span>(<span class="pl-smi">result</span>) {
 <span class="pl-smi">chayns</span>.<span class="pl-smi">dialog</span>.<span class="pl-c1">alert</span>(<span class="pl-s"><span class="pl-pds">'</span>Passbooks<span class="pl-pds">'</span></span>, <span class="pl-c1">JSON</span>.<span class="pl-en">stringify</span>(result));
});</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynspasskitisinstalledidentifier)<a name="user-content-isInstalled">chayns.passKit.isInstalled(identifier)</a>

Checks if a specific passbook is installed.

**Supported Platforms**

*   iOS

**Parameter**

*   identifier: string - Passbook identifier.

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-smi">passKit</span>.<span class="pl-en">isInstalled</span>(identifier).<span class="pl-en">then</span>(<span class="pl-k">function</span>(<span class="pl-smi">result</span>) {
 <span class="pl-smi">chayns</span>.<span class="pl-smi">dialog</span>.<span class="pl-c1">alert</span>(<span class="pl-s"><span class="pl-pds">'</span>Passbooks<span class="pl-pds">'</span></span>, <span class="pl-c1">JSON</span>.<span class="pl-en">stringify</span>(result));
});</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsaddscrolllistenercallback-throttle)<a name="user-content-addScrollListener">chayns.addScrollListener(callback, throttle)</a>

Adds a listener for scroll event by user.

**Supported Platforms**

*   ChaynsWeb

**Parameter**

*   callback : function - The function that will get executed on scroll.
*   throttle (Optional) : int - Event will be fired all (default 200) ms only.

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">addScrollListener</span>(<span class="pl-k">function</span>(<span class="pl-smi">data</span>) {
 <span class="pl-en">console</span>.<span class="pl-c1">log</span>(<span class="pl-c1">JSON</span>.<span class="pl-en">stringify</span>(data));
});</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynssetscreenorientationorientation)<a name="user-content-setScreenOrientation">chayns.setScreenOrientation(orientation)</a>

Sets the orientation of the screen.

**Supported Platforms**

*   Android
*   iOS

**Parameter**

*   orientation : int - Default: 0, Portrait: 1, Landscape: 2

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">setScreenOrientation</span>(<span class="pl-c1">2</span>)</pre>

</div>

* * *

### [](https://github.com/TobitSoftware/chayns-js/wiki/basic-functions#chaynsfindsitename-skip-take)<a name="user-content-findSite">chayns.findSite(name, skip, take)</a>

This method allows you to search for chayns sites by name. It will return an array containing site objects.

**Parameter**

*   name : string - The name or a part of the name of the site you are looking for.
*   skip (optional) : int - Skips the specified number of the first results.
*   take (otpional) : int - The max number of results you want to get.

**Result**

*   appstoreName : string - The name of the site.
*   facebookId : string - The id of the facebook site the chayns site belongs to.
*   siteId : string - The identifier of the chayns site.
*   locationId : int - Another identifier of the chayns site.

<div class="highlight highlight-source-js">

<pre><span class="pl-smi">chayns</span>.<span class="pl-en">findSite</span>(<span class="pl-s"><span class="pl-pds">'</span>Tobit.Software<span class="pl-pds">'</span></span>, <span class="pl-c1">0</span>, <span class="pl-c1">5</span>).<span class="pl-en">then</span>(<span class="pl-k">function</span>(<span class="pl-smi">data</span>) {
 <span class="pl-en">console</span>.<span class="pl-c1">log</span>(data);
});</pre>

</div>

</div>

</div>