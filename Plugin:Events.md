Events
------

When an element is converted into wheel color picker, there are a few events you can bind.

### change
`since 2.1`<br />
```
$(elm).on('change', function);
```
The change event is sent to an element when its value changes, either by typing directly or by using the color picker. The event handler will be triggered once the element loses focus.

### colorchange
`since 3.0.6`<br />
```
$(elm).on('colorchange', function);
```
The 'colorchange' event is sent to the input element when its value changes. This event works whenever the input button is displayed (popup layout) or not (block layout)`

### focus
`since 2.2` `buggy`<br />
```
$(elm).on('focus', function);
```
The focus event is sent to an element when it receives focus. 

**Note:** there's known bug where the input triggers focus event everytime user clicks on the popup (moving sliders). This only happens to color picker with `layout="popup"` option with jQuery 1.9+ due to an issue with jQuery focus event in version 1.9+.

### blur
`since 2.2` `buggy`<br />
```
$(elm).on('blur', function);
```
The blur event is sent to an element when it loses focus.

**Note:** the blur event is currently buggy on color picker with `layout="popup"`, where it receives blur event when user clicks on the popup (moving sliders). Also, this feature does not work with jQuery 1.8+.

### sliderdown
`since 2.2`<br />
```
$(elm).on('sliderdown', function);
```
The sliderdown event occurs when user presses mouse down over a slider or a wheel.

### sliderup
`since 2.2`<br />
```
$(elm).on('sliderup', function);
```
The sliderup event occurs when user release mouse click over a slider or a wheel.

### slidermove
`since 2.2`<br />
```
$(elm).on('slidermove', function);
```
The slidermove event occurs when user moves a slider cursor by holding mouse button.
