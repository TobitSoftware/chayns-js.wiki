This is a collection of media features.
I.e. you can show image galleries with a lightbox function or you can make use of an image upload function.

### Table of Contents
1. [Gallery](#gallery)
2. [Images](#images)
3. [Miscellaneous](#misc)

## <a name="gallery">Gallery</a>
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

### <a name="getUrls">chayns.ui.gallery.getUrls(id)</a>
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

## <a name="images">Image</a>
These are useful functions in case you're working with images. You can open images in a lightbox mode or open an upload dialog for images.

**Supported Platforms**
* Android
* iOS
* ChaynsWeb

***

### chayns.openImage(urls, start)
The images specified in the url array is shown in gallery mode.

**Parameter**
* urls : string[] - List of image urls.
* start (optional) : int - If you're providing more than one image, you can specify which image to show at first.

```JavaScript
chayns.openImage(['https://tobit.com/chayns/Content/img/chayns_intro.png'], 0);
```

***

### chayns.uploadImage()
An Upload-Image-Dialog will be opened. The function allows to upload the image directly from the gallery or use the camera to take a photo. The picture is saved on a server for 24 hours and will be deleted afterwards. The callback-function returns the path of the image.

**Result**
* url : string - The url to the image saved on our server.

```JavaScript
chayns.uploadImage().then(function(data) {
 chayns.dialog.alert('Uploaded image to.. ', JSON.stringify(data))
});
```

## <a name="misc">Miscellaneous</a>
These are some additional functions that are using media elements such like video or sound.

**Table of Contents**
* [Open Video](#openVideo)
* [Save Appointment](#saveAppointment)
* [Play Sound](#playSound)

***

### <a name="openVideo">chayns.openVideo(url)</a>
The video specified in the URL is shown in video mode.

**Supported Platforms**
* Android
* iOS
* ChaynsWeb

**Parameter**
* url : string - The url referring to the video to show.

```JavaScript
chayns.openVideo('https://chayns.tobit.com/medien/locations/378/Videos/510486662298168_1042382722441890_1042382722441890.mp4');
```

***

### <a name="saveAppointment">chayns.saveAppointment()</a>
This method allows you to save an appointment to the smarthpone calendar.

**Supported Platforms**
* Android
* iOS
* myChaynsApp

**Parameter**
* name : string - The name of the appointment
* location : string - The location of the appointment
* description : string - A description for the appointment
* start : Date - The start date
* end : Date - The end date

```JavaScript
var start = new Date(2015, 4, 22, 00, 00, 00);
var end = new Date(2015, 4, 25, 23, 59, 00);
chayns.saveAppointment({
 'name': 'Campus-Days',
 'location': 'Tobit.Campus, Ahaus',
 'description': 'Best time of the year',
 'start': start,
 'end': end
});
```

***

### <a name="playSound">chayns.playSound(url, playOnMute)</a>
The audio file specified in the URL will be played.

**Supported Platforms**
* Android
* iOS

**Parameter**
* url : string - The url referring to the audio file.
* playOnMute (optional) : boolean - The sound will be played even if the user device is muted.

```JavaScript
chayns.playSound('https://archive.org/download/testmp3testfile/mpthreetest.mp3');
```