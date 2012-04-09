This tutorial will teach you how to create a simple ["Hello World"](http://en.wikipedia.org/wiki/Hello_world_program) application using Eto.Forms

Preparing your Solution
-----------------------

1. Create a new **console** application in Visual Studio or MonoDevelop

	*Note:* Creating a console application is recommended as it'll add the least amount of 
	extraneous dependencies that you do not need.

2. Change the project type to **Executable with GUI**
	
	### MonoDevelop
	
	1. Right click on the project, select Options
	2. Go to Build > General
	3. Change *Compile Target* to "Executable with GUI"
	
	### Visual Studio
	
	1. Right click on the project, select Properties
	2. In the Application pane, set *Output Type* to "Windows Application"

3. Add a reference to **Eto.dll** to your project

	*Note:* You only need to reference System.dll.  Any references to other GUI frameworks, like 
	System.Windows.Forms should be removed.

Writing Eto.Forms code
----------------------

1. Create a new class for your main form:

		class MyForm : Form
		{
			public MyForm()
			{
				// sets the client (inner) size of the window for your content
				this.ClientSize = new Size(600, 400);
				
				// create a label
				var label = new Label { Text = "Hello Eto World" };
				
				// add the label to the window (using an extension method of DockLayout)
				this.AddDockedControl (label);
			}
		}

2. In your **main()** function, create an Application object and handle the Initialized event:

		var app = new Application ();
		
		app.Initialized += delegate {
			// only create new controls/forms/etc during or after this event
			app.MainForm = new MyForm ();
			app.MainForm.Show ();
		};
		
		app.Run (args);

Running your application
------------------------

To run your application, you will need to include one or more of the platform assemblies along with
your executable.

**For Windows:** Eto.dll and Eto.Platform.Wpf.dll and/or Eto.Platform.Windows.dll

**For Linux / Unix:** Eto.dll and Eto.Platform.Gtk.dll

**For OS X:** For OS X, you need to create an [Application Bundle](http://en.wikipedia.org/wiki/Application_bundle). 
	You can use the [MacAppTemplate.app](https://github.com/picoe/Eto/tree/master/Resources) as a 
	template for your app bundle, or use a MonoMac project in MonoDevelop on OS X.
	
Using [MacAppTemplate.app](https://github.com/picoe/Eto/tree/master/Resources) will require the user
to install the [Mono Framework](http://www.go-mono.com/mono-downloads/) for your application to run.
When the user runs your app without doing so, they will be prompted to install mono if it is not
already installed. To do this:

1. Make a copy of the MacAppTemplate.app directory and it's contents. Name it after your app
	(e.g. **MyApp.app**)

2. Copy your exe, and any support dll's into the *MyApp.app/Contents/Resources* directory

	*Note:* Make sure you include Eto.dll and Eto.Platform.Mac.dll

3. Modify *MyApp.app/Contents/MacOS/Launcher*, and change the *APP_NAME* and *ASSEMBLY* variables
	to match your application name and startup executable respectively
	
4. Modify *MyApp.app/Contents/Info.plist*, and set your application's name and identifier.

5. (optional, but recommened) Add an icon and handled file type extensions, if any.
	See [Anatomy of a Mac OS X Application Bundle](http://developer.apple.com/library/mac/documentation/CoreFoundation/Conceptual/CFBundles/BundleTypes/BundleTypes.html#//apple_ref/doc/uid/10000123i-CH101-SW19)
	for information on what you can include in the application bundle.

If you use a [MonoMac](http://www.mono-project.com/MonoMac) project, you can bundle the mono 
framework inside your .app, so that your users can just run the app directly.  This is also required
if you want your app to be published on the Mac App Store.




	
	

	