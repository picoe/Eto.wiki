To use Eto.Forms within an existing application, you need to initialize Eto.Forms after the startup of your app using the following to 'attach' to the existing application (make sure to change the platform to the one you want):

```C#
new Eto.Forms.Application(Eto.Platforms.WinForms).Attach();
```

Then, you should be able to use any Eto.Forms code!

## Using Eto.Forms controls within a native application

To use an Eto.Forms control as a child of a native control, you need to reference the platform assembly you are targeting (e.g **Eto.WinForms.dll**), which will provide a Eto.Forms.Control.ToNative() extension, which returns the native platform control:

```C#
using Eto.Forms;

// ...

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

Helpers are also provided to wrap native controls as an Eto.Forms control.  Each platform assembly comes with a `ToEto()` extension method in the `Eto.Forms` namespace. For example, to embed a windows forms control in an Eto.Forms application, reference both **Eto.dll** and **Eto.WinForms.dll**, and do the following:

```C#
using Eto.Forms;

// ...

System.Windows.Forms.Control myWinFormsControl = new MyWinFormsControl();

Eto.Forms.Control myWinFormsControlAsEto = myWinFormsControl.ToEto();

```

## Samples

Full samples of how to do both types of integration are provided in the [Samples folder](https://github.com/picoe/Eto/tree/develop/Samples).
