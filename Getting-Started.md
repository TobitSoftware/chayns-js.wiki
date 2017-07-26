If you are about to use the chayns api you need to initialize it first.<br>
Here you can find information to the relating methods. Keep in mind that the chayns.register method is optional to use.

For using chayns you need to include the chayns script to your projects. In addition, the chayns styles must also be loaded so that all functions work properly.

***

### chayns.ready
After the document and chayns are loaded, 'chayns.ready' returns a promise that you can work with.<br>
You can predefine some parameters using chayns.register, explained below.<br>
On success the function in the first '.then'-block will be invoked. If an error occurs the function in the '.catch'-block will be executed instead. The second '.then' function will always be invoked.

**Supported Platforms**
* Android 
* iOS
* ChaynsWeb

```JavaScript
chayns.ready.then(function() {
  console.log('Chayns is ready, environment loaded', chayns.env);
}).catch(function() { 
  console.log('No chayns environment found');
}).then(function () { 
  console.log('Will always be executed');
});
```

***

### chayns.register(config) (optional)
Registers the Tapp with the given config. This function and all parameters are optional. It has to be executed before the chayns.ready function.

**Supported Platforms**
* Android
* iOS
* ChaynsWeb

**Parameter**
* strictMode (optional) : boolean - If true, chayns functions with wrong parameters wont be executed. Default: true.
* appName (optional) : string - Sets the Tapp name to distinguish logs or local storage entries.
* cssPrefix (optional) : string - Sets a css class prefix. Default prefix is 'chayns-'.
* callbackPrefix (optional) : string - Sets a callback name prefix to prevent overwriting.
* initialHeight (optional) : int - Specifies the initial height for the tapp.
* autoResize (optional) : boolean - Disables auto resizing for the tapp. Default: false.

## Introduction
If you want to start working with chayns, there a just a few steps to go so your tapp project is ready.

**Requirements**
* chayns environment (chayns®site, chayns®app or [ChaynsWebLight](https://github.com/TobitSoftware/chayns-web-light))

This [introduction project](http://developers.chayns.net/JSGettingStarted) will implement a simple [personfinder](https://github.com/TobitSoftware/chayns-css/wiki/Form-Elements#person-finder), which will let you search for users that have logged in to your chayns site (you need to be logged in to use the search input).
In addition an alert dialog will pop up displaying the name of the current logged in user, to show you how to access the user object and how to use one of the ui functions as an example.

In case you want to use one of the templates we offer, you can skip the first two steps and start with step 3.<br>
The following templates are currently available. You can get more details inside the repositories.
* [chayns-template-es6](https://github.com/TobitSoftware/chayns-template-es6)
* [chayns-template-esnext-react](https://github.com/TobitSoftware/chayns-template-esnext-react)
* [chayns-template-esnext-react-alt](https://github.com/TobitSoftware/chayns-template-esnext-react-alt)
* [chayns-template-es6-angular2](https://github.com/TobitSoftware/chayns-template-angular2)

### Step 1 - Create the index.html
1. Create a new file called index and change it's file type to html
2. Open the file and insert the following code
```HTML
<!DOCTYPE html>
<html>
 <head>
  <!--Add Meta-Tags for scaling etc.-->
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no, minimum-scale=1, maximum-scale=1"/>
  <meta http-equiv="X-UA-Compatible" content="IE=edge"/>
  <meta charset="utf-8">

  <title>Tapp</title>

  <!--Load the chayns styles-->
  <link rel="stylesheet" href="https://chayns-res.tobit.com/API/V3.1/css/chayns.min.css">
 </head>
 <body> <!-- the following tapp-classes provide the tapp-typical styles. More information in the chayns-css repository -->
  <div class="tapp" style="min-height: 650px;"> <!-- setting the min-height so the list displayed by the personfinder wont get cut below the tapp height -->
   <div class="tapp__intro">
    <h1>Example Tapp</h1>
    <p>
     This tapp shows you the basics of working with the chayns® API.
     Log in for using the features of this tapps.
    </p>
   </div>

   <div class="tapp__content">
    <div class="content__card"> <!-- adds a white background for highlighting content -->
     <h3>Person Finder</h3>
     <p>This element allows you to search for chayns® users by using an input. A list with selectable users will be displayed.</p>
     <!-- the personfinder already works with only the chayns script and stylesheet being loaded -->
     <!-- the attribute 'finder' is provided by the chayns api and  makes this input field search for users -->
     <input id="personfinder" type="text" class="input" finder="person" placeholder="name" style="width: 100%">
    </div>
   </div>
  </div>
  <!--Load the js chayns API-->
  <script src="https://chayns-res.tobit.com/API/V3.1/js/chayns.min.js"></script>
 </body>
</html>
```
In this snippet, two external files are loaded via the Tobit CDN
* The first one is the [chayns stylesheet](https://github.com/TobitSoftware/chayns-css)
* The second one is the chayns api script

### Step 2 - Initializing chayns
1. Create a new script tag below the implementation of chayns
2. Use the following promise to initialize chayns
```JavaScript
chayns.ready.then(function () {
//inside this block you can use any chayns function
});
```

### Step 3 - Add the tapp
Now the index.html file is created and you can make it a tapp.
1. Make your index.html file accessable via a webserver 
2. Go to your chayns site -> Configuration -> Tapps -> Add Tapp -> External Content
3. Choose a name for the tapp (e.g. 'chayns introduction') and insert the url pointing to your index.html file in the url field
4. Now take a look at the side menu and select your tapp. <br>
You should see a blank tapp. Thats because now content was added yet. For adding content you may want to try out the chayns style [getting started](https://github.com/TobitSoftware/chayns-css).

**Note: If you are using a template and skipped the first two steps, locate the chayns.ready-block inside the index.js file.**

### Step 4 - Using chayns
Now you are ready to use chayns functions inside the chayns.ready-block
1. Extend the block used above by any chayns function. <br>
In this case we will be using a dialog function and access the user object
2. Insert the following code into the chayns.ready promise

```JavaScript
if (chayns.env.user.isAuthenticated) { //checks if an user is logged in
 var userName = chayns.env.user.name; //storing the user userName to a variable
 chayns.dialog.alert('Username', userName); //showing an alert dialog that views the name of the current user
}
```
Now reload the tapp and there you go: a chayns dialog displaying the name of the current logged in user shows up.<br>
You also can type in any name to the input field and any user of your site that has this name will be listed.

### Code 
Your final result of the tapp code (if not using a template) should look like the following.
In addition the final tapp can be seen [here](http://developers.chayns.net/JSGettingStarted).

```HTML
<!DOCTYPE html>
<html>
 <head>
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no, minimum-scale=1, maximum-scale=1"/>
  <meta http-equiv="X-UA-Compatible" content="IE=edge"/>
  <meta charset="utf-8">

  <title>Tapp</title>

  <link rel="stylesheet" href="https://chayns-res.tobit.com/API/V3.1/css/chayns.min.css">
 </head>
 <body>
  <div class="tapp" style="min-height: 650px;">
   <div class="tapp__intro">
    <h1>Example Tapp</h1>
    <p>This tapp shows you the basics of working with the chayns® API.</p>
   </div>

   <div class="tapp__content">
    <div class="content__card">
     <h3>Person Finder</h3>
     <p>This element allows you to search for chayns® users by using an input. A selected user will be logged to the console.</p>
     <input id="personfinder" type="text" class="input" finder="person" placeholder="name" style="width: 100%">
    </div>
   </div>
  </div>
  <script src="https://chayns-res.tobit.com/API/V3.1/js/chayns.min.js"></script>
  <script>
    chayns.ready.then(function () {
      //adding functionality to the person finder. It now logs the selected user to the console
      //get the personfinder via queryselector and add an chayns-event 'fnderChange' to it
      var finder = document.getElementById("personfinder");
      finder.addEventListener("finderChange", function (data) { console.log(data.user); });

      //Creating a variable for being used in the following dialog. Inserting a placeholder text in case no user is logged in.
      var userName = "No user found. Log in to display your name here.";
      if (chayns.env.user.isAuthenticated) { //checks if an user is logged in
        userName = chayns.env.user.name; //storing the userName to a variable
      }
      chayns.dialog.alert('Username', userName); //showing an alert dialog that views the name of the current user (or the placeholder text)
    });
  </script>
 </body>
</html>
```