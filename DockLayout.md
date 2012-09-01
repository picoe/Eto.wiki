The Dock Layout allows you to fill a container entirely with a specified control.

This is useful when you want to add a container to another container.

	var layout = new DockLayout (myContainer);

	// add a splitter with two panes
	var splitter = new Splitter ();
	splitter.Panel1 = new ListBox ();
	splitter.Panel2 = new TextArea ();

	layout.Content = splitter;

Or, use the extension method as a shortcut:

	// add a splitter with two panes
	var splitter = new Splitter ();
	splitter.Panel1 = new ListBox ();
	splitter.Panel2 = new TextArea ();

	// use extension method to do the same as creating the layout and setting the content
	myContainer.AddDockedControl (splitter);
	