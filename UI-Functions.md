# UI Functions

This is a collection of UI features, which are especially interesting if you want to interact with your user.<br>
I.e. you can show WaitCursors while requesting data or dialogs for displaying some data.<br>
See the full list below.

### Table of Contents
1. [Dialog](#dialog)
2. [WaitCursor](#waitcursor)
3. [FloatingButton](#floatingbutton)
4. [Overlay](#overlay)

## <a name="dialog">Dialog</a>
The dialog functions offers you the opportunity to interact with the user as you can show five different customizable dialogs.

**Supported Platforms**
* Android
* iOS
* ChaynsWeb

**Table of Contents**
* [alert](#alert)
* [confirm](#confirm)
* [date](#date)
* [select](#select)
* [input](#input)

***

### <a name="alert">chayns.dialog.alert(title, message)</a>
Shows an alert dialog with an 'ok-button'. Its promise returns the value 1, when the button is pressed.

**Parameter**
* title : string - The title shown as a headline on top of the dialog.
* message (optional) : string - The text shown below the title.

**Result**
* buttonType : int - Values: OK(1), Cancel(-1)

```JavaScript
chayns.dialog.alert('Alert Dialog', 'This is an alert dialog')
  .then(console.log);
```

***

### <a name="confirm">chayns.dialog.confirm(title, message, buttons)</a>
Shows a confirm dialog. You can agree or disagree to this dialog. In the apps there is also the possibility to leave the dialog using the back button or by tapping outside the dialog window (confirmation type: cancel).

**Parameter**
* title : string - The title shown as a headline on top of the dialog.
* message (optional) : string - The text shown below the title.
* buttons (optional) : object[] - An array that contains the buttons shown in the dialog. You need to pass two objects with the name (string: text, name of the button) and buttonType (int: buttonType, the return value of the button - Values: -1, 0, 1).

**Result**
* buttonType : int - Values: Yes(1), No(0), Cancel(-1)

```JavaScript
chayns.dialog.confirm('Confirm Dialog', 'This is a statement to confirm or to deny.')
  .then(console.log);
```
```JavaScript
chayns.dialog.confirm('Confirm Dialog', 'This is a statement to confirm or to deny.', [
  {text: 'sample 1', buttonType:1},
  {text: 'sample 2', buttonType:0}])
  .then(console.log);
```

***

### <a name="date">chayns.dialog.date(config)</a>
Shows a date-picker-dialog. The type of dialog can be changed to DATE, TIME and DATE_TIME.

**Parameter**
* config : object - An object that contains the following parameters.
* dateType : int - The type of date the dialog should display. chayns.dialog.dateType contains the different formats and it specific values.
* preselect (optional) : date - The date that is preselected when the dialog shows up.
* minDate (optional) : date - The lowest date that can be picked.
* maxDate (optional) : date - The highest date that can be picked.
* minuteInterval (optional) : int - Steps for minute select. Valid steps are 1,2,3,4,5,6,10,15,20 and 30.

**Result**
* time : timestamp - The selected date given in seconds since 1970 (in apps: -1 if cancelled).

```JavaScript
var preSelect = new Date(2016, 0, 14, 0, 0, 0);
var minDate = new Date(2016, 0, 1, 0, 0, 0);
var maxDate = new Date(2020, 0, 1, 0, 0, 0);
var minuteInterval = 1;
chayns.dialog.date({
 'dateType': chayns.dialog.dateType.DATE_TIME,
 'preSelect': preSelect,
 'minDate': minDate,
 'maxDate': maxDate,
 'minuteInterval': 1
}).then(console.log);
```

***

### <a name="select">chayns.dialog.select(config)</a>
Shows a select dialog. The selected values are returned as an array. How to set up the list items is described in the parameters section.

**Parameter**
* config : object - An object containing the folliwing parameters.
* title : string - The title shown as a headline on top of the dialog.
* message (optional) : string - The text shown below the title.
* quickfind (optional) : boolean - If true, a search input will be shown. It can be used to search for item names.
* multiselect (optional) : boolean - If true, you can select multiple items.
* buttons (optional) : object[] - An array that contains the buttons shown in the dialog. You need to pass two objects.
* list : object[] - This defines the list items. Their structure is build as shown in the following: {name: ‘name’, value: 'optional value', image: 'optional url', isSelected: optional true/false}.

**Result**
* buttonType : int - Values: Yes(1), No(0), Cancel(-1).
* selection : object[] - Contains the following result values. One object represents one selected item.
* selection.name : string - The name of the selected item.
* selection.value: object - The value of the selected item. If not set the value is equal to the items name.

```JavaScript
chayns.dialog.select({
 title: 'Select Dialog',
 message: 'Please select one:',
 quickfind: 0,
 multiselect: 0,
 list: [{
  name: 'Item 1'
 }, {
  name: 'Item 2',
  isSelected: true
 }, {
  name: 'Item 3'
 }, {
  name: 'Item 4'
 }]
}).then(console.log);
```

***

### <a name="input">chayns.dialog.input(config)</a>
Shows an input dialog. It gives you the opportunity to enter a text. If 'Yes' is pressed, the dialog will return the given text.

**Parameter**
* config : object - Contains the following parameters
* title : string - The title shown as a headline on top of the dialog.
* message (optional) : string - The text shown below the title.
* placeholderText (optional) : string - The placeholder shown in the dialogs input field.
* text (optional) : string - a pre defined text in the dialogs input field instead of a placeholder 
* buttons (optional) : object[] - An array that contains the buttons shown in the dialog. You need to pass two objects with the name (string: text -> name of the button) and buttonType (int: buttonType -> the return value of the button).

**Result**
* buttonType : int - Values: Yes(1), No(0), Abort(-1)
* text: string - The entered text.

```JavaScript
chayns.dialog.input({
 title: 'Questioning',
 message: 'You may also comment this.',
 placeholderText: 'Enter your text here',
 buttons: [{
     text: 'Yes',
     buttonType: 1
 },{
     text: 'No',
     buttonType: 0
 }]
}).then(console.log);
```

## <a name="waitcursor">WaitCursor</a>
Shows a circular wait cursor in the center of the screen, colored in the Tapps colorscheme.

**Supported Platforms**
* Android
* iOS
* ChaynsWeb

***

### <a name="showWaitCursor">chayns.showWaitCursor(text, timeout)</a>
Shows the WaitCursor. After the timeout (default 5 seconds) the wait cursor will show a text.

**Parameter**
* text (optional) : string - The Text that will be shown after the timeout.
* timeout (optional) : int - The time, after the wait cursor will show the text.

```JavaScript
chayns.showWaitCursor()
```

***

### <a name="hideWaitCursor">chayns.hideWaitCursor()</a>
Hides the wait cursor.

```JavaScript
chayns.hideWaitCursor()
```

## <a name="floatingbutton">Floating Button</a>
Function to display and hide the floating button. The floating button is fixed in its position and wont move on scroll. It may be customized with given parameters and is placed on the bottom right display.

**Supported Platforms**
* Android
* iOS
* ChaynsWeb

***

### <a name="showFloatingButton">chayns.showFloatingButton(config)</a>
Shows or updates the floating button.

**Parameter**
* config : object - An object that contains the other parameters.
* callback : function - Will be executed onClick.
* text (optional) : string - Text set inside the button. Replaces the icon.
* color (optional) : string - ARGB hex-value sets the color of the icon.
* colorText (optional) : string - ARGB hex-value sets the color of the icons text.
* icon (optional) : string - Use FontAwesome or FontTS as icon ('fa-' or 'ts-'). The icon will be replaced, if the text property is set. Reference: http://fortawesome.github.io/Font-Awesome/3.2.1/icons/
* position (optional) : int - `chayns.floatingButtonPosition.LEFT`/`CENTER`/`RIGHT`

```JavaScript
chayns.showFloatingButton({
  'color': '#225252',
  'icon': 'ts-tobit',
  'position': chayns.floatingButtonPosition.CENTER
}, () => {
  chayns.dialog.alert('', 'FloatingButton pressed');
});
```

***

### <a name="hideFloatingButton">chayns.hideFloatingButton()</a>
Hides the floating button.

```JavaScript
chayns.hideFloatingButton();
```

## <a name="overlay">Overlay</a>
Function to display and hide the overlay. The overlay will be visible over the entire page.

**Supported Platforms**
* Android
* iOS
* ChaynsWeb

***

### <a name="showOverlay">chayns.showOverlay(color, transition)</a>
Shows or updates the Overlay.

**Parameter**
* color (optional) : string - ARGB hex-value sets the color of the Overlay.
* transition (optional) : string - Transition duration in seconds e.g. '2s'.

```JavaScript
chayns.showOverlay('#0f225252', '2s');
```

***

### <a name="hideOverlay">chayns.hideOverlay(transition)</a>
Hides the overlay.

**Parameter**
* transition (optional) : string - Transition duration in seconds e.g. '2s'.

```JavaScript
chayns.hideOverlay('3s');
```
