To debug your application using a Mac platform in Xamarin Studio on OS X, you need to create a MonoMac (free) or Xamarin.Mac (paid) application project. This has the benefit of creating your .app bundle for you, and if you are using Xamarin.Mac, you can bundle mono inside your application so that your users are not required to install mono.

Follow these steps:

1. Create a new *Empty* Xamarin.Mac or MonoMac application
2. Modify the Info.plist file and set the "Main Interface" setting to blank
3. Add references to **Eto.dll** and one of the following:
	* **Eto.Mac.dll** (for MonoMac),
	* **Eto.XamMac.dll** (for Xamarin.Mac classic),
	* **Eto.XamMac2** (for Xamarin.Mac unified).
4. Add a Program.cs to start your app, usually with the following:
```
using System;
using Eto.Forms;

namespace MyApp
{
	public static class Program
	{
		[STAThread]
		public static void Main(string[] args)
		{
			// MainForm is usually from a shared assembly
			new Application().Run(new MainForm());
		}
	}
}
```
5. Add or reference a shared assembly with your ```MainForm``` class

Now, you should be able to run and debug your app within Xamarin Studio!