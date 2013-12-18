Internal Data
-------------

The color picker plugin utilizes jQuery `data()` capability to store internal data. Here's the list of jQuery data used by the plugin. All names are prefixed by "jQWCP." namespace to avoid collisions. These data are located at input (text) field. Therefore, to access the data, use `$('input#field-name').data('jQWCP.something');`

### jQWCP.settings
Contains all options passed by user scripts. See [Options](wiki/Documentation#options) for details.

### jQWCP.inputElm
Reference to the input element.

### jQWCP.widget
Reference to the widget element.

### jQWCP.color
Currently selected color. To get/set this value please use `setColor()` or `getColor()` instead.

Internal Properties
-------------------

Besides the options, which are stored under `jQWCP.settings` jQuery data structure, the color picker also stores properties under the same structure as options. However, these properties are meant for the plugin internal use only and should not be changed by user. Furthermore, we're planning to move these properties to separate data structure. We document it here for the plugin's developers reference.

### hasInit
`boolean`
True when widget has been initialized. This is to prevent double initialization.

### lastValue
`since 2.1`<br />
`string` Last value of the text field when the color picker is popped up. This is used to determine whether the value is changed or not when color picker widget is closed to trigger `onchange` event.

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
