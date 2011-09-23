Each [Container](https://github.com/picoe/Eto/blob/master/Source/Eto/Forms/Container.cs) based control (such as Panel, Window, GroupBox, etc) uses a Layout object to add child controls.  There are currently three layouts:

- [[TableLayout]] - Similar to how an HTML table works, with a single control per cell
- [[PixelLayout]] - Specify X,Y co-ordinates for the position of each control (from Upper-Left)
- [[DockLayout]] - Fill entire container with a single child control
- [[DynamicLayout]] - Dynamic hierarchical horizontal and vertical layout

Layouts are implemented so that you do NOT need to specify a size for the control (although you can if you want).  This allows the layout to automatically size the container to fit the child controls, which works nicely across different platforms.

Example use of a table layout:

	var panel = new Panel();
	var layout = new TableLayout(panel, 2, 5);  // creates a 2x5 table

	// add some controls to the Panel using the table layout
	layout.Add(new Label{ Text = "First Line" }, 0, 0);
	layout.Add(new TextBox(), 1, 0);

	layout.Add(new Label{ Text = "Second Line" }, 0, 1);
	layout.Add(new ComboBox(), 1, 1);

	layout.Add(new Label{ Text = "Third Line" }, 0, 2);
	layout.Add(new ListBox(), 1, 2);
