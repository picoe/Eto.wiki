The Dock Layout allows you to fill a container entirely with a specified control.

This is useful when you want to add a container to another container.

	// create a splitter with two panes
	var splitter = new Splitter ();
	splitter.Panel1 = new ListBox ();
	splitter.Panel2 = new TextArea ();

	// add the splitter to a container, using its entire content area
	var layout = new DockLayout (myContainer);
	layout.Content = splitter;

Or, use the extension method as a shortcut:

	// create a splitter with two panes
	var splitter = new Splitter ();
	splitter.Panel1 = new ListBox ();
	splitter.Panel2 = new TextArea ();

	// use extension method to do the same as creating the layout and setting the content
	myContainer.AddDockedControl (splitter);
	