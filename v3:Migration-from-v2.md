## Obsolete Options

### alpha
The `alpha` option was used to show/hide alpha slider which has been marked as deprecated since 2.0. In version 3.0, setting/getting `alpha` option will invoke `setAlpha()` or `getAlpha()` method which has different function, to adjust alpha value.

If you still use this option to show/hide alpha slider, please use `sliders` option instead. Below is a sample code to show/hide alpha slider on the left of preview column.
```javascript
$('#toggle-btn').click(function() {
    var sliders = $('#color-input').wheelColorPicker('sliders');
    // To show alpha
    if(sliders.indexOf('a') < 0) {
        sliders.replace('p', 'ap');
    }
    // To hide alpha
    else {
        sliders.replace('a', '');
    }
    $('#color-input').wheelColorPicker('sliders', sliders);
}
```
