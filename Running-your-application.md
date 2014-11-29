To run your application, you will need to include one or more of the platform assemblies along with your executable.

**For Windows:** Eto.dll and Eto.Wpf.dll and/or Eto.WinForms.dll

**For Linux / Unix:** Eto.dll and Eto.Gtk2.dll and/or Eto.Gtk3.dll

**For OS X:** For OS X, you need to create an [Application Bundle](http://en.wikipedia.org/wiki/Application_bundle). You can use the [MacAppTemplate.app](https://github.com/picoe/Eto/tree/master/Resources) as a template for your app bundle, or use a MonoMac or Xamarin.Mac project in Xamarin Studio on OS X.
	
Using [MacAppTemplate.app](https://github.com/picoe/Eto/tree/master/Resources) will require the user to install the [Mono Framework](http://www.go-mono.com/mono-downloads/) for your application to run.
When the user runs your app, they will be prompted to install mono if it is not already installed. The [Eto.Platform.Mac.Template](https://www.nuget.org/packages/Eto.Platform.Mac.Template/) nuget package will create the .app bundle for you, however to do this manually follow these steps:

1. Make a copy of the MacAppTemplate.app directory and it's contents. Name it after your app (e.g. **MyApp.app**)

2. Copy your exe, and any support dll's into the *MyApp.app/Contents/MonoBundle* directory

	*Note:* Make sure you include Eto.dll and Eto.Mac.dll

3. Modify **MyApp.app/Contents/Info.plist**, and change the *MonoBundleExecutable* to match your startup executable, and set your application's name and identifier.
	
4. (optional, but recommened) Add an icon and handled file type extensions, if any.
	See [Anatomy of a Mac OS X Application Bundle](http://developer.apple.com/library/mac/documentation/CoreFoundation/Conceptual/CFBundles/BundleTypes/BundleTypes.html#//apple_ref/doc/uid/10000123i-CH101-SW19)
	for information on what you can include in the application bundle.

If you use a [Xamarin.Mac](http://xamarin.com) project instead, you can bundle the mono framework inside your .app, so that your users can just run the app directly.  This is also required if you want your app to be published on the Mac App Store.
