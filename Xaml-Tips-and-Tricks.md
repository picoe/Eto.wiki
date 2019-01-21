Some useful hints when using Eto's Xaml (.xeto) for defining your UI:


## Using images or other resources:

1. Add your image(s) to the project
2. Set them as **embedded resource**
3. In the .xeto file, use the `{Resource ...}` markup extension:
```xml
<ImageView Image="{Resource MyAssembly.Path.To.Image.png, MyAssembly}" />
```
note: you can omit the assembly at the end if your code behind class is in the same assembly.