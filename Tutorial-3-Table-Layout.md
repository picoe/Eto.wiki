The DynamicLayout is by far the most flexible layout available in Eto.Forms. It allows you to create a hierarchichal horizontal and vertical spans of content with one control.

Essentially, a DynamicLayout is just a series of TableLayout controls which is constructed based on the content you add to it.


## Simple Table

Using a DynamicLayout for a simple table is actually a lot easier to maintain than using a TableLayout and having to specify the x/y co-ordinates for each control added.

In this tutorial, we will start from [[Tutorial 1 Hello Eto.Forms]].

1. Create a new DynamicLayout object
	
		var layout = new DynamicLayout();

2. Begin a horizontal row of controls

		layout.BeginHorizontal();

3. Add controls for each column.  We are setting xscale to true to make each column use an equal portion of the available space.

		layout.Add(new Label { Text = "First Column" }, xscale: true);
		layout.Add(new Label { Text = "Second Column" }, xscale: true);
		layout.Add(new Label { Text = "Third Column" }, xscale: true);

4. End the horizontal section

		layout.EndHorizontal();

5. To add a new row, begin another horizontal section and add more controls:

		layout.BeginHorizontal();
		layout.Add(new TextBox { Text = "Second Row, First Column" });
		layout.Add(new ComboBox { DataStore = new ListItemCollection { new ListItem { Text = "Second Row, Second Column" } } });
		layout.Add(new CheckBox { Text = "Second Row, Third Column" });
		layout.EndHorizontal();

6. By default, the last row & column of a table expands to fill the rest of the space.  We can add one last row with nothing in it to make the space empty.  Since we are not in a horizontal group, calling Add() adds a new row.

		layout.Add(null);
		
7. Set the content of the form to use the layout

		Content = layout;
		
		
Next: [[Tutorial 3 Dynamic Layout]]