You can specify the behaviour of each button on the watch when the page is active (visible to the user) by implementing the functions below. This is essentially overriding them from the basePage.js.

### Single Click Events
When the user clicks one of the buttons, top, bottom, left, right, or face the corresponding method will be called.

```javascript
  rightButtonEvent() {
  }

  leftButtonEvent() {
  }

  topButtonEvent() {
  }

  bottomButtonEvent() {
  }

  faceButtonEvent() {
  }
```
for example the leftButtonEvent() is overridden on the client/src/js/pages/contactsPage/contactsPage.js
```javascript
  leftButtonEvent() {
    this.navigate('/');
  }
```

### Long Hold Button Events
When you click on any of the buttons and hold it for longer than 750 milliseconds, you trigger the hold button events instead. 

```javascript
  rightButtonEventHold() {
  }

  leftButtonEventHold() {
  }

  topButtonEventHold() {
  }

  bottomButtonEventHold() {
  }

  faceButtonEventHold() {
  }
```

### Double Click Events
Two rapid clicks of the buttons trigger the double click event.

```javascript
  rightButtonEventDoubleClick() {
  }

  leftButtonEventDoubleClick() {
  }

  topButtonEventDoubleClick() {
  }

  bottomButtonEventDoubleClick() {
  }

  faceButtonEventDoubleClick() {
  }
```