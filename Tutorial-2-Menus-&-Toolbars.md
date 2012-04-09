Most desktop platforms have similar features and functionality with menus and toolbars, with a few exceptions:

* Mac OS X applications typically only have a single toolbar
* Mac OS X applications require certain menu items in your app for standard actions to work, such as Cut/Copy/Paste/Undo/Redo/etc.

Eto.Forms makes dealing with these exceptions very easy.

## Actions vs. ToolBar and MenuBar

In Eto.Forms, you can create your toolbars and menus directly using the ToolBar and MenuBar classes. However, it is recommended to use Actions to create them instead. This has a few advantages:

* Action code is separated from menu or toolbar button UI
* You can share the same action between the menu and toolbar

## Add actions to your code

In this tutorial, we will start from [[Tutorial 1 Hello Eto.Forms]].

1. Create a new custom action

2. Add your new action to the menu

3. Add your new action to the toolbar

4. Add standard actions