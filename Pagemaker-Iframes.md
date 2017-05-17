# Pagemaker™ Iframes
This page will help you getting started with using iframes inside the chayns® Pagemaker.

### Table of Contents
1. [Explanation](#Explanation)
2. [Configuration](#Configuration)
3. [Differences to normal Tapps](#Differences)
4. [Pitfalls](#Pitfalls)
5. [Widgets](#Widgets)

## <a name="Explanation">Explanation</a>
* **What are pagemaker iframes?**<br>
    Pagemaker iframes are widgets or even full projects that can be inserted into an existing pagemaker tapp. You're able to use the chayns® API in those iframes and you can add as many as you want to the tapp.
* **How can I use them?**
    1. As chayns® manager go to a pagemaker tapp
    2. Switch to the manager mode using the modeswitch
    3. Click the floatingButton to open the items menu
    4. Select the item with the angle brackets symbol (the iframe container will be added to the tapp)
    5. Now you can specify the source url to the resources and the height of the iframe 
    6. Special case: chayns® API - If you want to use the api in the iframe click on the menu button and activate the chayns® API. The iframe will set some necessary url parameters to the url
    7. That's it! The iframe can now be seen by your users. 

## <a name="Configuration">Configuration</a>
There are three options to configure for the iframe
1. Height of the iframe (in px)
2. URL (src attribute) of the iframe
3. Use of the chayns® API (activate/deactivate)<br>
    The activation will add some required url parameters to the source url

## <a name="Differences">Differences</a>
The pagemaker iframes got some differences compared to casual tapps. 
1. Pagemaker Iframes got no tappId <br>
    Some chayns functions depending on the tappid may not be used. 
    You still can provide a fixed tappId using url parameters (see examples below).
2. Smaller width than casual tapps (since it's inside the tapp)<br>
    Keep in mind that the 'tapp'-class provides some distances to its surroundings. Remove the padding of the iframe for a proper design.

## <a name="Pitfalls">Pitfalls</a>
These are the challenges facing the usage of iframes inside the pagemaker.
1. The iframe does not allow <b>'mixed content'-conflicts</b>. chayns® sites without a ssl-certification are basically not allowed.
2. The iframe got <b>no autogrow</b> functionality.
3. The url parameters set if using the chayns® API <b>could break external contents</b> (e.g. facebook videos)

## <a name="Widgets">Widgets/Samples</a>
There is already a [collection](https://github.com/TobitSoftware/chayns-snippets/tree/master/PagemakerWidget) of ready-to-use samples you can add by url.
* [Sharingbar](https://github.com/TobitSoftware/chayns-snippets/tree/master/PagemakerWidget/Sharingbar)<br>
    Social media bar to share your chayns® site directly to the platforms.
* [Google Navigator](https://github.com/TobitSoftware/chayns-snippets/tree/master/PagemakerWidget/MapsNavigation)<br>
    Simple navigator widget to direct your users and customers to the desired location. It offers a preview of the aimed map area.
* [Template](https://github.com/TobitSoftware/chayns-snippets/tree/master/PagemakerWidget/chayns-template-widget)<br>
    If you want to build your very own widget, check out this template. It will help you setting up a project using the chayns api as a pagemaker widget.