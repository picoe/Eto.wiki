The DynamicLayout is the most flexible layout for Eto.Forms.  Internally, it uses [[TableLayout]] Panels to create its content. Unlike other layouts, the DynamicLayout can only be modified during creation.  Once generated, the controls cannot be moved or re-positioned like a [[TableLayout]] or [[PixelLayout]]

Controls in a dynamic layout can be positioned vertically and horizontally.  Each vertical set of controls can be aligned with controls in previous horizontal sections, giving a very easy way to build forms.

Note that starting with v2.0, the [[TableLayout]] is the preferred layout to use.

## Example

This example creates a top section with two columns (one for the field label, and the other for the data entry), and a second section that has three columns (a spacer and two buttons aligned to the right).

	var layout = new DynamicLayout(this);

	layout.BeginVertical (); // create a fields section
	layout.BeginHorizontal ();
	layout.Add (new Label { Text = "Field 1" });
	layout.Add (new TextBox (), true); // true == scale horizontally
	layout.EndHorizontal ();

	layout.BeginHorizontal ();
	layout.Add (new Label { Text = "Field 2" });
	layout.Add (new ComboBox (), true);
	layout.EndHorizontal ();
	layout.EndVertical ();

	layout.BeginVertical (); // buttons section
	layout.BeginHorizontal ();
	layout.Add (null, true); // add a blank space scaled horizontally to fill space
	layout.Add (new Button { Text = "Cancel" });
	layout.Add (new Button { Text = "Ok" });
	layout.EndHorizontal ();
	layout.EndVertical ();

Or, in short form:

	var layout = new DynamicLayout(this);

	layout.BeginVertical (); // fields section
	layout.AddRow (new Label { Text = "Field 1" }, new TextBox ());
	layout.AddRow (new Label { Text = "Field 2" }, new ComboBox ());
	layout.EndVertical ();

	layout.BeginVertical (); // buttons section
	// passing null in AddRow () creates a scaled column
	layout.AddRow (null, new Button { Text = "Cancel" }, new Button { Text = "Ok" });
	layout.EndVertical ();
	