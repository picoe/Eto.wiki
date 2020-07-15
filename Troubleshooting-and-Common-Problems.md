When troubleshooting errors in Eto.Forms, be sure to check the inner exception(s).  You can do this by adding `$exception.GetBaseException()` to the watch window after an exception is thrown.

### Problem: WPF platform does not run, but other platforms do  
**Exception thrown**: Eto.HandlerInvalidException: Could not create instance of type Eto.Forms.IForm  
**Base exception**: InvalidOperationException: The calling thread must be STA, because many UI components require this.  
**Solution**: Add [STAThread] to your Main() method  


### Problem: Newtonsoft.Json is clearly available, Eto.Json refuses to load it.
**Exception thrown**: System.IO.FileLoadException: Could not load file or assembly 'Newtonsoft.Json, Version=4.5.0.0, Culture=neutral, PublicKeyToken=30ad4fe6b2a6aeed' or one of its dependencies. The located assembly's manifest definition does not match the assembly reference.
**Solution**: Use the following runtime redirect in your app.config file:

    <runtime>
        <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
            <dependentAssembly>
                <assemblyIdentity name="Newtonsoft.Json" publicKeyToken="30ad4fe6b2a6aeed" culture="neutral" />
                <bindingRedirect oldVersion="0.0.0.0-6.0.0.0" newVersion="6.0.0.0" />
            </dependentAssembly>
        </assemblyBinding>
    </runtime>

### Problem: The .app bundle application compiled on Windows does not run on Mac
This is usually because the executable bit is not set on the executable file within the .app bundle.  Since windows file systems (NTFS, usually) do not support executable bits like *nix file systems, this information is lost.

For development or testing purposes, you can get your apps to run on Mac by running these commands:

```
chmod +x MyApplication.Desktop.app/Contents/MacOS/MyApplication.Desktop
xattr -c MyApplication.Desktop.app
```

In order to distribute your apps to run on the Mac they should be [code signed and notarized](https://developer.apple.com/developer-id/).  Details on how to do that via command line are [here for code signing](https://developer.apple.com/library/archive/documentation/Security/Conceptual/CodeSigningGuide/Procedures/Procedures.html#//apple_ref/doc/uid/TP40005929-CH4-SW2) and [here for notarization](https://developer.apple.com/documentation/xcode/notarizing_macos_software_before_distribution/customizing_the_notarization_workflow).

You should also package your app in a .dmg or .pkg for distribution.  [This site](https://www.recitalsoftware.com/blogs/148-howto-build-a-dmg-file-from-the-command-line-on-mac-os-x) has some good details on how to do that.
### Problem: My Mac application doesn't run from the command line
To run an .app bundle on macOS you cannot use mono or dotnet at the command line to run it, you must run the native executable to launch the application using MonoMac or Xamarin.Mac, or use open. The native executable is within the `Contents/MacOS` folder in the .app bundle. E.g. from Terminal:

```
./MyApplication.Desktop.app/Contents/MacOS/MyApplication.Desktop
```

or

```
open MyApplication.Desktop.app
```

### Problem: My Xamarin.Mac project compiles, but quits immediately
This is usually caused when you have something set for the `NSMainNibFile` setting in your `Info.plist` file.  It is by default set to *MainMenu*.  To fix this, set it to blank.  In Xamarin Studio:

1. Double click on the Info.plist file
2. Set the **Main Interface** box to blank
3. Save and run your application again.

You can also follow [[these directions|Running & Debugging a Mac application in Xamarin Studio]] to create a new MonoMac/Xamarin.Mac project.

### Problem: When distributing an OS X app to users, the application quits with the message "The operation couldn’t be completed. (OSStatus error -67062.)"
This is caused because you are archiving the .app bundle on your Mac, which will include the __MACOS folder in the archive to set file permissions, etc.  You must create a .zip archive without the __MACOS folder by zipping on Windows, or following [these instructions](http://stackoverflow.com/questions/10924236/mac-zip-compress-without-macosx-folder) on OS X.

### Problem: GTK# v2 app is not running on windows.
This can happen sometimes when the paths aren't set up correctly by the GTK#2 installer, and is not a problem with Eto.Forms.  Uninstalling then re-installing GTK# v2 (from [here](http://www.mono-project.com/download/#download-win)) and rebooting your machine usually works.  See [here](https://github.com/picoe/Eto/issues/442) for details if you want to get around this issue.

### Problem: I'd like to run Gtk on Windows or Mac.
See [[this wiki page|How to run Gtk platform on Windows, Linux, and Mac.]].