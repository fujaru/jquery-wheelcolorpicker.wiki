The new version 2 of this plugin was completely rewritten from stratch. Although some functions and options have been replaced or made redundant by better solutions, they remain exists to maintain compatibility and marked deprecated. These deprecated features are no longer maintained and could be removed at future releases. Therefore, you should make sure not to use the deprecated features and do migration as necessary.

## Obsolete Options

### dir
Previously, `dir` option was used to determine the location of image files. The plugin now uses separate CSS file to setup the color picker appearance and its images so the `dir` option is no longer needed. Instead of setting `dir`, now you have to include additional CSS file to the page in order to make the plugin work:
    <link type="text/css" rel="stylesheet" href="path/to/css/wheelcolorpicker.css" />

### inverseLabel
Inverse text color has known readability issue when Value near 0.5 is chosen. It has been replaced with black/white color which has better readability.

### validate
This option has been renamed to `autoConvert`.


## Deprecated Options

### color
Individual color channel values are now consistently stored as an object. By implementing this way we now have several alternatives to retrieve and set color values:

**Set color value**

To set the color, Use `$(input).wheelColorPicker('setValue', value)` instead.

Alternatives:

1. Use `$(input).wheelColorPicker('setRgb', r, g, b)` to set color using RGB colors.
2. Use `$(input).wheelColorPicker('setRgba', r, g, b, a)` to set color using RGB colors with alpha value.colors.
3. Use `$(input).wheelColorPicker('setHsv', h, s, v)` to set color using HSV colors.
4. Use `$(input).wheelColorPicker('setHsva', h, s, v, a)` to set color using HSV colors with alpha value.
5. Use `$(input).wheelColorPicker('setAlpha', a)` to set only the alpha value.
6. Use `$(input).wheelColorPicker('setColor', object)` to set color using either RGB(A) or HSV(A) as an object.

**Get color value**

To retrieve color, use `$(input).wheelColorPicker('getValue', format)` instead.

Alternatives:

1. Use `$(input).wheelColorPicker('getColor') to get all color components (RGBHSVA) in a JS object.

### alpha
The new plugin now has 7 sliders which can be displayed/hidden individually. The alpha slider is one of them, which can be set using `sliders` option.

For example, to have the **color wheel**, **value**, and **alpha** slider, use `$(input).wheelColorPicker('sliders', 'wva');`

More information about the `sliders` option can be viewed [here](Documentation#sliders);

### userinput
This option is planned to be removed. You should directly set the input element to **read-only**.

**If `userinput` is true**
    $(input).attr('readonly', true);

**If `userinput` is false**
    $(input).removeAttr('readonly');


## Obsolete Methods

### updateColor
This method has been replaced with `setColor`.

### updateValue
This method was intended for internal use. The newer plugin code doesn't need this method anymore.

## Deprecated Methods

### color
See [deprecated color option](#color).

### updateSelections
This method was intended for internal use. This method updates the slider and wheel cursor positions to match the currently selected color. If you ever needed this method, the same functionality can be done by doing these:

    $(input).wheelColorPicker('redrawSliders'); // To redraw slider backgrounds
    $(input).wheelColorPicker('updateSliders'); // To update slider positions

## Theming

Version 2 has a very different DOM structure, hence the previous CSS definition will no longer work. If you have previously made your own theme, here's the basic guidelines to help you convert:

1. Change `#jQWheelColorPickerDlgSomething` to `.jQWCP-wSomething`. Version 2 supports multiple instances of color picker, so we use CSS classes instead of ID.
2. `#jQWheelColorPickerDlg` becomes `.jQWCP-wWidget`
3. `#jQWheelColorPickerDlgWheel` becomes `.jQWCP-wWheel`
4. `#jQWheelColorPickerDlgCross` becomes `.jQWCP-wWheelCursor`
5. `#jQWheelColorPickerDlgArrow` becomes `.jQWCP-scursor`. This class is used for all sliders.
6. `#jQWheelColorPickerDlgSlider` becomes `.jQWCP-slider`. This class is used for all sliders.

See [Theming](Theming) for more information regarding theming.