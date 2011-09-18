System Requirements
-------------------

To build, test & run Cocoa (MonoMac) and iOS (MonoTouch) applications, you must be developing on OS X.
Conversely, to build, test & run WPF applications, you must be developing on Windows.

## Windows

On windows, you can target Windows Forms, GTK, and (eventually) WPF/WinRT

* Visual Studio 2010 (C# Express)
* For GTK: [GTK for Microsoft .NET](http://www.go-mono.com/mono-downloads/download.html)

### Restrictions

* Cannot build MonoMac/MonoTouch applications

## OS X

* [Mono 2.10 SDK](http://www.go-mono.com/mono-downloads/download.html)
* [MonoDevelop 2.6 or greater](http://monodevelop.com)
* For Cocoa: [MonoMac from git](https://github.com/mono/monomac)
* for iOS: [MonoTouch](http://ios.xamarin.com/)

### Restrictions

* Cannot build WPF applications
* Windows Forms applications can be built, but do not run properly due to bugs in mono's implementation

## Linux

* [Mono 2.10](http://www.go-mono.com/mono-downloads/download.html)
* [MonoDevelop 2.6 or greater](http://monodevelop.com)
* For GTK: gtk-sharp


### Restrictions

* Cannot build WPF, Cocoa, or iOS applications
* Windows Forms applications can be built, but do not run properly due to bugs in mono's implementation
