# System Requirements

To build, test & run Cocoa/MonoMac and iOS/MonoTouch applications, you must be developing on OS X.
Conversely, to build & run WPF applications, you must be developing on Windows.

## Windows

On Windows, you can target Windows Forms, GTK, and WPF.

* Visual Studio 2010 (C# Express)
* For GTK: [GTK for Microsoft .NET](http://www.go-mono.com/mono-downloads/download.html)

### Restrictions

* Cannot build iOS/MonoTouch applications
* Can build Cocoa/MonoMac applications, but cannot run them

## OS X

* [Mono 2.10 MDK/SDK](http://www.go-mono.com/mono-downloads/download.html)
* [MonoDevelop 2.8 or greater](http://monodevelop.com)
* For iOS: [MonoTouch](http://ios.xamarin.com/)

### Restrictions

* Cannot build or run WPF applications
* Windows Forms applications can be built, but do not run properly due to bugs in mono's implementation

## Linux

* [Mono 2.10](http://www.go-mono.com/mono-downloads/download.html)
* [MonoDevelop 2.6 or greater](http://monodevelop.com)
* For GTK: gtk-sharp (usually installed with MonoDevelop)

### Restrictions

* Cannot build WPF or iOS/MonoTouch applications
* Can build Cocoa/MonoMac applications, but not run them
* Windows Forms applications can be built, but do not run properly due to bugs in mono's implementation
