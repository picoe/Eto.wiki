These are the system requirements for developing/contributing to Eto.Forms.

## Windows

On Windows, you can target WPF, WinRT, Windows Forms, and GTK.

* Visual Studio 2013 (including [Express for Windows Desktop](http://go.microsoft.com/?linkid=9832280&clcid=0x409) or [Community Edition](http://visualstudio.com/free))
* (optional) For GTK: [GTK for Microsoft .NET](http://www.go-mono.com/mono-downloads/download.html)

### Restrictions

* Cannot build or run Xamarin.iOS or Xamarin.Mac applications
* Can build Cocoa/MonoMac applications, but cannot run them

## OS X

On Mac OS X, you can target Cocoa/MonoMac and GTK.

* [Mono 3.x MDK/SDK](http://www.mono-project.com/download/)
* [Xamarin Studio or Monodevelop 5.x or greater](http://monodevelop.com)
* For iOS: [Xamarin.iOS](http://xamarin.com/platform)
* For AppStore/Bundled Mac apps: [Xamarin.Mac](http://xamarin.com/platform)

### Restrictions

* Cannot build or run WPF applications
* Windows Forms applications can be built, but do not run properly due to bugs in mono's implementation

## Linux

On Linux, you can target GTK

* [Mono 3.x](http://www.mono-project.com/download/)
* [MonoDevelop 5.x or greater](http://monodevelop.com)
* For GTK: gtk-sharp (usually installed with MonoDevelop)

### Restrictions

* Cannot build WPF, Xamarin.iOS, Xamarin.Android, or Xamarin.Mac applications
* Can build Cocoa/MonoMac applications, but not run them
* Windows Forms applications can be built, but do not run properly due to bugs in mono's implementation
