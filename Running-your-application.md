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

3. Modify **MyApp.app/Contents/MacOS/Launcher**, and change the *APP_NAME* and *ASSEMBLY* variables
	to match your application name and startup executable respectively
	
4. Modify **MyApp.app/Contents/Info.plist**, and set your application's name and identifier.

5. (optional, but recommened) Add an icon and handled file type extensions, if any.
	See [Anatomy of a Mac OS X Application Bundle](http://developer.apple.com/library/mac/documentation/CoreFoundation/Conceptual/CFBundles/BundleTypes/BundleTypes.html#//apple_ref/doc/uid/10000123i-CH101-SW19)
	for information on what you can include in the application bundle.

If you use a [MonoMac](http://www.mono-project.com/MonoMac) project, you can bundle the mono 
framework inside your .app, so that your users can just run the app directly.  This is also required
if you want your app to be published on the Mac App Store.
