Note the following requires v2 of Eto.Forms or later (currently, the develop branch)

To use Eto.Forms within an existing application, you need to initialize Eto.Forms after the startup of your app using the following to 'attach' to the existing application (make sure to change the platform to the one you want):

```C#
new Eto.Forms.Application(Eto.Platforms.WinForms).Attach();
```

Then, you should be able to use any Eto.Forms code!

## Using Eto.Forms controls within a native application

To use an Eto.Forms control as a child of a native control, you need to reference the platform assembly you are targeting (e.g Eto.WinForms.dll), which will provide a Control.ToNative() extension, which returns the native control for the specified control:

```C#
// create eto control
var etoControl = new Eto.Forms.Panel();

// get native container for the control
System.Windows.Forms.Control myEtoControlAsWinForms = eto.ToNative(true); // true when adding to a native control directly

// add native container to a native control
var myWinFormsControl = new System.Windows.Forms.Panel();
myEtoControlAsWinForms.Dock = System.Windows.Forms.DockStyle.Fill;
myWinFormsControl.Controls.Add(myEtoControlAsWinForms);
```

## Using native controls within Eto.Forms

Coming soon!