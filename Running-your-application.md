To run your application, you will need to include one or more of the platform nuget packages in your executable project.

**For Windows:**
- [Eto.Platform.Wpf](https://www.nuget.org/packages/Eto.Platform.Wpf/): for Windows Presentation Foundation (recommended)
- [Eto.Platform.Windows](https://www.nuget.org/packages/Eto.Platform.Windows/): for Windows Forms

**For Linux / Unix:**
- [Eto.Platform.Gtk](https://www.nuget.org/packages/Eto.Platform.Gtk/): for Gtk 3.14+ and includes Gtk# assemblies as nuget dependencies (recommended)
- [Eto.Platform.Gtk2](https://www.nuget.org/packages/Eto.Platform.Gtk2/): for Gtk# 2.12, and requires gtk-sharp2
- [Eto.Platform.Gtk3](https://www.nuget.org/packages/Eto.Platform.Gtk3/): for Gtk# 3.0 and requires gtk-sharp3

**For macOS:** 

- [Eto.Platform.Mac](https://www.nuget.org/packages/Eto.Platform.Mac/): 32-bit, requires mono to be installed
- [Eto.Platform.Mac64](https://www.nuget.org/packages/Eto.Platform.Mac64/): 64-bit, requires mono to be installed (recommended)
- [Eto.Platform.XamMac](https://www.nuget.org/packages/Eto.Platform.XamMac/): For Xamarin.Mac classic projects
- [Eto.Platform.XamMac2](https://www.nuget.org/packages/Eto.Platform.XamMac2/): For Xamarin.Mac unified mobile or full projects (recommended)

The Eto.Platform.Mac and Eto.Platform.Mac64 nuget packages will create an .app bundle (or folder) in the project output directory, even when built on non-mac platforms. When the user runs your app on macOS, they will be prompted to install mono if it is not already installed. 

If you use a [Xamarin.Mac](http://xamarin.com) project, you can bundle the mono framework inside the .app, so that your users can just run the app directly without installing any dependencies.  However, it can only be built on a Mac using VS for Mac.  This is required if you want your app to be published on the Mac App Store.