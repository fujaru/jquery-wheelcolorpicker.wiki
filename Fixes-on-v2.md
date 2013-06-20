The new version 2 introduces various fixes over issues which persisted on version 1.

**MULTIPLE INSTANCES**

In version 1, the plugin shares some settings and data across color picker instances causing unexpected issues when there are many color inputs in a single page. This issue has been addressed by attaching each data and settings to their respective input element using jQuery data feature.

**WHEEL & SLIDER DRAGGING**

Wheel crosshair and slider drag boundary has been fixed. Now you can freely drag the cursor without getting it stuck.

**METHOD CHAINING**

One of jQuery features is method chaining. This plugin now supports method chaining, so you can do something like `$(input).wheelColorPicker('setColor', "#ff0000").wheelColorPicker('show');`

Planned Migrations
------------------

In this development stage, there are a few features left that have not yet been migrated to version 2. They are listed here for developer's reference.

**DESTROY METHOD**

Destroy the color picker and return the input elm to its original state.


