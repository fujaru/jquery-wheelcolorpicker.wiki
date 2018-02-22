Options
-------

There are various way to get or set options.

**1. To set multiple options at initialization:**
```js
$(elm).wheelColorPicker( options )
``` 

**2. To set options via HTML:**
```html
<input type="text" data-wheelcolorpicker data-wcp-option1="value" data-wcp-option2="value" />
```
where `option1` and `option2` (and so on) are option names you could find below.

**3. To set one option value:**
```js
$(elm).wheelColorPicker( 'optionName', value )
```

**4. To get option value:**
```js
$(elm).wheelColorPicker( 'optionName' )
```

***

### alpha 
`deprecated by 2.0` `obsolete by 3.0`<br />
`boolean` Force the color picker to use alpha value despite its selected color format. This option is deprecated. Use sliders = "a" instead.

### animDuration 
`since 2.0`<br />
`number` Duration for transitions such as fade-in and fade-out.

### autoFormat 
`since 3.0`<br />
`boolean` Automatically convert inputted value to speified format.

### autoResize
`since 3.0`<br />
`boolean` Automatically resize container width. If set to `false`, you could manually adjust size with CSS.

### color 
`deprecated by 2.0` `obsolete by 3.0`<br />
`mixed` Initial value in any of supported color value format or as an object. Setting this value will override the current input value.

### cssClass 
`since 2.0`<br />
`string` CSS Classes to be added to the color picker. Separated by space.

### format
`since 1.x`<br />
`string` Color naming style. See [[colorToStr|Plugin:Helper-Functions#colortostr]] for all available formats.

### hideKeyboard
`since 2.4`<br />
`boolean`
Keep input blurred to avoid on screen keyboard appearing. This option is useful for mobile browser, but desktop user will not be able to type on the input element if this option is enabled.

### htmlOptions
`since 2.3`<br />
`boolean` Load options from HTML attributes. To set options using HTML attributes, prefix these options with 'data-wcp-' as attribute names.

### inverseLabel 
`deprecated by 2.0`<br />
`boolean` use inverse color for input label instead of black/white color.

### layout 
`since 2.0`<br />
`string [block|popup]`
Layout mode.

### live 
`since 2.0`<br />
`boolean` Enable dynamic slider gradients.

### mobile
`since 3.0`<br />
`boolean` Display mobile-friendly layout when opened in mobile device.

### mobileWidth
`since 3.0`<br />
`number` Max screen width to use mobile layout instead of default one.

### preserveWheel
`since 1.x` `deprecated by 3.0`<br />
`boolean` preserve color wheel shade when slider position changes. If set to true, changing color wheel from black will reset selectedColor.val (shade) to 1. 

**Note:** This option is deprecated by 3.0 since it has similar functionality as `live` option.

### preview
`since 1.x`<br />
`boolean` Enable live color preview on input field

### quality 
`since 2.0`<br />
`number` Rendering details quality. The normal quality is 1. Setting less than 0.2 may make the sliders ugly, while setting the value too high might affect performance.

### rounding
`since 2.3`<br />
`number` Round the alpha value to N decimal digits. Default is 2. Set -1 to disable rounding.

### sliderLabel 
`NOT IMPLEMENTED`<br />
`boolean` Show labels for each slider.

### sliderValue 
`NOT IMPLEMENTED`<br />
`boolean` Show numeric value of each slider.

### sliders 
`since 2.0`<br />
`string [whsvrgbap]` String combination of sliders. If null then the color picker will show default values, which is "wvp" for normal color or "wvap" for color with alpha value. 

Since version 3.0 the order of letters affects slider positions.

`w` color wheel<br />
`h` hue slider<br />
`s` saturation slider<br />
`v` value slider<br />
`r` red slider<br />
`g` green slider<br />
`b` blue slider<br />
`a` alpha slider<br />
`p` color preview<br />

### snap
`since 2.5`<br />
`boolean` Snap color wheel and slider position on 0.0, 0.5, and 1.0.

### snapTolerance
`since 2.5`<br />
`number` Snap if slider position falls within defined tolerance value. For example, setting snapTolerance to 0.05 will snap slider position between 0.45 and 0.55 to 0.5.

### userinput 
`deprecated by 2.0`<br />
`boolean` Enable picking color by typing directly. Instead of using this option, please use `readonly="readonly"` attribute on the input field.

### validate 
`deprecated by 2.0` `reintroduced in 3.0`<br />
`boolean` When userinput is enabled, force the value to be a valid format. If user input an invalid color, the value will be reverted to last valid color. See also [autoFormat](#autoformat) option.
