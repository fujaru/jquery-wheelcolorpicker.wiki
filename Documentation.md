Options
-------

There are various way to get or set options.

1. To set multiple options at once:
`$(elm).wheelColorPicker( options )` 

2. To set one option value:
`$(elm).wheelColorPicker('optionName', value)`

3. To get option value:
`$(elm).wheelColorPicker('optionName')`

### format
Color naming style. See [colorToStr](#colortostr) for all available formats.

### live
Boolean Enable dynamic slider gradients.

### preview
Boolean Enable live color preview on input field

### userinput
(Deprecated) Boolean Enable picking color by typing directly

### validate
(Deprecated) Boolean When userinput is enabled, always convert the input value to a specified format. This option is deprecated. use autoConvert instead.

### autoConvert
Boolean Automatically convert inputted value to speified format.

### color
Mixed Initial value in any of supported color value format or as an object. Setting this value will override the current input value.

### alpha
(Deprecated) Boolean Force the color picker to use alpha value despite its selected color format. This option is deprecated. Use sliders = "a" instead.

### inverseLabel
(deprecated) Boolean use inverse color for input label instead of black/white color.

### preserveWheel
Boolean preserve color wheel shade when slider position changes. If set to true, changing color wheel from black will reset selectedColor.val (shade) to 1.

### cssClass
Object CSS Classes to be added to the color picker.

### width [todo]
Mixed Color picker width, either in px or 'stretch' to fit the input width. If null then the default CSS size will be used.

### height [todo]
Integer Color picker height in px. If null then the default CSS size will be used.

### layout
`string [block|popup]`
Layout mode.

### animDuration
Number Duration for transitions such as fade-in and fade-out.

### quality
`number`
Number Quality factor. The normal quality is 1.

## sliders
`string [whsvrgbap]`
String combination of sliders. If null then the color picker will show default values, which is "wvp" for normal color or "wvap" for color with alpha value. Note that the order of letters does not affect the slider positions.

## showLabels
`boolean`
Show labels for each slider.

Methods
-------

Methods can be called by first selecting jQuery objects. The syntax is:
`$(elm).wheelColorPicker('methodName', arg1, arg2, ...)`

### alpha

### color

### destroy

### getColor

### getValue

### hide

### init

### redrawSliders

### setColor

### setHsv

### setRgb

### setValue

### show

### staticInit

### updateSelection

### updateSliders

Events
------

When an element is converted into wheel color picker, there are a few events you can bind.



Static Functions
----------------

Static functions can be called from without selecting any jQuery object. The syntax is:
`$.fn.wheelColorPicker.staticFunctionName()`

### colorToStr

### hsvToRgb

### rgbToHsv

### strToColor

Internal Functions
------------------

These functions are meant to be used internally and not exposed to outside of the library.
All internal functions are declared under `private` namespace, hence to call a function, use:
`private.functionName.call(this, arg1, arg2, ...)`.

### adjustWidget

### initWidget

### updateActiveControl

Internal Event Handlers
-----------------------

These event handlers are bound to certain events internally to make the wheel color picker work seamlessly.

### onBodyMouseMove

### onBodyMouseUp

### onInputChange

### onInputKeyup

### onPopupDlgMouseDown

### onPopupDlgMouseUp

### onSliderCursorMouseDown

### onSliderMouseDown

### onWheelCursorMouseDown

### onWheelMouseDown
