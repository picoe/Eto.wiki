## Windows

On Windows, you can target WPF, Windows Forms, and GTK.

* Visual Studio 2012 (or Express for Windows Desktop)
* For GTK: [GTK for Microsoft .NET](http://www.go-mono.com/mono-downloads/download.html)

### Restrictions

* Cannot build or run iOS/MonoTouch applications
* Can build Cocoa/MonoMac applications, but cannot run them

## OS X

On Mac OS X, you can target Cocoa/MonoMac and GTK.

* [Mono 2.10 MDK/SDK](http://www.go-mono.com/mono-downloads/download.html)
* [MonoDevelop 3.0 or greater](http://monodevelop.com)
* For iOS: [MonoTouch](http://ios.xamarin.com/)

### Restrictions

* Cannot build or run WPF applications
* Windows Forms applications can be built, but do not run properly due to bugs in mono's implementation

## Linux

On Linux, you can target GTK

* [Mono 2.10](http://www.go-mono.com/mono-downloads/download.html)
* [MonoDevelop 3.0 or greater](http://monodevelop.com)
* For GTK: gtk-sharp (usually installed with MonoDevelop)

### Restrictions

* Cannot build WPF or iOS/MonoTouch applications
* Can build Cocoa/MonoMac applications, but not run them
* Windows Forms applications can be built, but do not run properly due to bugs in mono's implementation
