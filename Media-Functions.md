This is a collection of media features.
I.e. you can show image galleries with a lightbox function or you can make use of an image upload function.

### Table of Contents
1. [Gallery](#Gallery)
2. [Images](#Images)
3. [Miscellaneous](#misc)

## Gallery
Creates and manages a gallery from image urls.

**Supported Platforms**
* Android
* iOS
* ChaynsWeb

**Table of Contents**
* [create](#create)
* [setUrls](#setUrls)
* [getUrls](#getUrls)
* [addUrl](#addUrls)
* [removeUrl](#removeUrl)

***

### <a name="create">chayns.ui.gallery.create(id, urls)</a>
Creates a gallery with the provided urls.

**Parameter**
* id : string - The unique id of the gallery.
* urls : string[] - The image urls.

```JavaScript
document.getElementById('#identifier').appendChild(
  chayns.ui.gallery.create('MyGallery', ['myImage.jpg'])
);
```

***

### <a name="setUrls">chayns.ui.gallery.setUrls(id, urls)</a>
This method replaces the gallerys urls by the urls in this array and returns true on success.

**Parameter**
* identifier : string - The id of the gallery.
* urls : string[] - The image urls that will be set for the gallery.

```JavaScript
chayns.ui.gallery.setUrls('MyGallery', ['myImage.jpg']);
```

***

### <a name="getUrls">chayns.ui.galery.getUrls(id)</a>
This method returns an array containing all urls of the gallery (only works if the gallery was created using JavaScript).

**Parameter**
* id : string - Id of the specific galelry.

**Result**
* urls : string[] - An array containg all image urls set for the gallery.

```JavaScript
chayns.dialog.alert('', 
  JSON.stringify(chayns.ui.gallery.getUrls('MyGallery'))
);
```

***

### <a name="addUrl">chayns.ui.gallery.addurl(id, url)</a>
This method adds an image url to the gallery and returns true on success.

**Parameter**
* id : string - Id of the gallery.
* url : string - The image url.

```JavaScript
chayns.ui.gallery.addUrl('MyGallery', 'myImage.jpg');
```

***

### <a name="removeUrl">chayns.ui.gallery.removeUrl(id, url)</a>
Removes the urls of the gallery.

**Parameter**
* id : string - Id of the gallery.
* url : string - The image url.

```JavaScript
chayns.ui.gallery.removeUrl('MyGallery', 'myImage.jpg');
```