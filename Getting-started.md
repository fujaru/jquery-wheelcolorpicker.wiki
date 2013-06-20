# Installation

Installing Wheel Color Picker plugin is pretty straightforward! First, you should already have downloaded this plugin and, of course, jQuery library. If not, go to [jQuery Plugin Registry](http://plugins.jquery.com/wheelcolorpicker/) to download it.

Now you have them in your hands.

1. First, **extract** Wheel Color Picker archive to anywhere in your website directory. You might want to put them this way:
  1. jquery.wheelcolorpicker.js to be placed inside /js/
  2. css/* files to be placed inside /css/
  3. Other than those js file and css dir, you can discard them.
2. Second, on your html page, add these lines to the `<head>` section:
   `<link type="text/css" rel="stylesheet" href="path/to/css/wheelcolorpicker.css" />`
   `<script type="text/javascript" src="path/to/js/jquery-1.7.1.min.js"></script>`
   `<script type="text/javascript" src="path/to/js/jquery.wheelcolorpicker.js"></script>`
   If your website has dark dominant colors, you may wish to use `wheelcolorpicker.dark.css` file instead of `wheelcolorpicker.css`
3. Create an `input` element which you want to convert it into color picker.
   `<input type="text" name="color" id="ColorInput" value="#ff0000" />`
4. Now add a javascript block (commonly in `<head>` section):
   `<script type="text/javascript">`
   `$(function() {`
   `$('#ColorInput').wheelColorPicker();`
   `});`
   `</script>`
5. That's it!