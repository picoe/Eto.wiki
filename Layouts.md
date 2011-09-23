Each [Container](https://github.com/picoe/Eto/blob/master/Source/Eto/Forms/Container.cs) based control (such as Panel, Window, GroupBox, etc) uses a Layout object to add child controls.  There are currently three layouts:

- [[TableLayout]] - Similar to how an HTML table works, with a single control per cell
- [[PixelLayout]] - Specify X,Y co-ordinates for the position of each control (from Upper-Left)
- [[DockLayout]] - Fill entire container with a single child control
- [[DynamicLayout]] - Dynamic hierarchical horizontal and vertical layout

Layouts are implemented so that you do NOT need to specify a size for the control (although you can if you want).  This allows the layout to automatically size the container to fit the child controls, which works nicely across different platforms.
