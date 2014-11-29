Contributing to Eto.Forms
=========================

Code conventions
----------------

The following general guidelines are used for Eto:

- Use Tabs, not Spaces
- Otherwise, follow Visual Studio default formatting rules

In Xamarin Studio, the rules are set in the project files so that code written should follow these guidelines when formatted regardless of your default settings.

For Visual Studio (and other editors), install the [Editor Config](http://editorconfig.org) addin to automatically use the correct settings without having to change them globally.

System Requirements
-------------------

These are the system requirements for developing and/or contributing to Eto.Forms.

### Windows

On Windows, you can target WPF, WinRT, Windows Forms, and GTK.

* Visual Studio 2013 (including [Express for Windows Desktop](http://go.microsoft.com/?linkid=9832280&clcid=0x409) or [Community Edition](http://visualstudio.com/free))
* (optional) For GTK: [GTK for Microsoft .NET](http://www.go-mono.com/mono-downloads/download.html)

Restrictions:

* Cannot build or run Xamarin.iOS or Xamarin.Mac applications
* Can build Cocoa/MonoMac applications, but cannot run them

### OS X

On Mac OS X, you can target MonoMac, Xamarin.Mac and GTK.

* [Mono 3.x MDK/SDK](http://www.mono-project.com/download/)
* [Xamarin Studio or Monodevelop 5.x or greater](http://monodevelop.com)
* For iOS: [Xamarin.iOS](http://xamarin.com/platform)
* For AppStore/Bundled Mac apps: [Xamarin.Mac](http://xamarin.com/platform)

Restrictions:

* Cannot build or run WPF applications
* Windows Forms applications can be built, but do not run properly due to bugs in mono's implementation

### Linux

On Linux, you can target GTK

* [Mono 3.x](http://www.mono-project.com/download/)
* [MonoDevelop 5.x or greater](http://monodevelop.com)
* For GTK: gtk-sharp (usually installed with MonoDevelop)

Restrictions:

* Cannot build WPF, Xamarin.iOS, Xamarin.Android, or Xamarin.Mac applications
* Can build Cocoa/MonoMac applications, but not run them
* Windows Forms applications can be built, but do not run properly due to bugs in mono's implementation

Building
--------

To build Eto.Forms and associated NuGet packages outside of your IDE, you can run the **Resources/package.sh** (linux/mac) or **Resources\package.cmd** (windows) scripts.  You can also pass a parameter to these scripts to set the new version.  E.g.

``./package.sh 2.1.0`` or ``package.cmd 2.1.0``

Pull Requests
-------------

Ensure your pull request builds and passes all tests on the CI (Continuous Integration) server [here](https://ci.appveyor.com/project/cwensley/eto). A check or X will show next to your pull request on github showing you the build status. 

Also, it is preferred if you rebase and squash your commits on the current develop branch instead of merging.  This keeps the change log clean and easy to read when looking at history, and also avoids many errors when manually merging conflicted files. Read up about it [here](http://www.google.com/search?q=github+rebase+and+squash).

Contributing Guidelines
-----------------------

1. **You agree to the licensing terms**

	Eto.Forms is [BSD-3 Licensed](http://opensource.org/licenses/BSD-3-Clause). By sending a pull request, you agree to license your contributions by the same license.


