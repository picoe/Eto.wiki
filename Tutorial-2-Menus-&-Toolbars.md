Most desktop platforms have similar features and functionality with menus and toolbars, with a few exceptions:

* Mac OS X applications typically only have a single toolbar
* Mac OS X applications require certain menu items in your app for standard actions to work, such as Cut/Copy/Paste/Undo/Redo/etc.

Eto.Forms makes dealing with these exceptions very easy.

## Actions vs. ToolBar and MenuBar

In Eto.Forms, you can create your toolbars and menus directly using the ToolBar and MenuBar classes. However, it is recommended to use Actions to create them instead. This has a few advantages:

* Action code is separated from menu or toolbar button UI
* You can share the same action between the menu and toolbar

## Add actions to your code

In this tutorial, we will start from [[Tutorial 1 Hello Eto.Forms]].

1. Create a new custom action
```
	public class MyAction : ButtonAction
	{
		public const string ActionID = "my_action";
		
		public MyAction ()
		{
			this.ID = ActionID;
			this.MenuText = "C&lick Me";
			this.ToolBarText = "Click Me";
			this.TooltipText = "This shows a dialog for no reason";
			this.Icon = Icon.FromResource ("MyResourceName.ico");
			this.Accelerator = Application.Instance.CommonModifier | Key.M;  // control+M or cmd+M
		}
		
		protected override void OnActivated (EventArgs e)
		{
			base.OnActivated (e);
			
			MessageBox.Show (Application.Instance.MainForm, "You clicked me!", "Tutorial 2", MessageBoxButtons.OK);
		}
	}
```
2. Register your action
```
	var actions = new GenerateActionArgs(this);
	
	actions.Actions.Add (new MyAction());
```
2. Add your new action to the menu
```
	var file = actions.Menu.FindAddSubMenu ("&File");
	file.Actions.Add (MyAction.ActionID);
```
3. Add your new action to the toolbar
```
	actions.ToolBar.Add (MyAction.ActionID);
```
4. Add standard actions
```
	Application.Instance.GetSystemActions (actions, true);
```
5. Create your menu & toolbar for your form
```
	this.Menu = actions.Menu.GenerateMenuBar ();
			
	this.ToolBar = actions.ToolBar.GenerateToolBar ();
```