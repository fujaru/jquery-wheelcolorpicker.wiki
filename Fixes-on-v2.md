The new version 2 introduces various fixes over issues which persisted on version 1.

**MULTIPLE INSTANCES**

In version 1, the plugin shares some settings and data across color picker instances causing unexpected issues when there are many color inputs in a single page. This issue has been addressed by attaching each data and settings to their respective input element using jQuery data feature.

**WHEEL & SLIDER DRAGGING**

Wheel crosshair and slider drag boundary has been fixed. Now you can freely drag the cursor without getting it stuck.

Planned Migrations
------------------

In this development stage, there are a few features left that have not yet been migrated to version 2. They are listed here for developer's reference.

**USERINPUT OPTION**

Allow typing on input box by setting `userinput` to **true**. 

**COLOR OPTION**

Set initial value.

**DESTROY METHOD**

Destroy the color picker and return the input elm to its original state.


