This tutorial will teach you how to create a simple ["Hello World"](http://en.wikipedia.org/wiki/Hello_world_program) application using Eto.Forms

1. Follow [[Preparing your solution]] to create your solution

2. Create a new class for your main form:

	```c#
	class MyForm : Eto.Forms.Form
	{
		public MyForm()
		{
			// sets the client (inner) size of the window for your content
			this.ClientSize = new Eto.Drawing.Size(600, 400);

			this.Title = "Hello, Eto.Forms";
		}
	}
	```

3. In your **Main()** method, create an Application object and run using your form:

	```c#
	using System;
	
	class Startup
	{
		[STAThread]
		public static void Main(string[] args)
		{
			new Eto.Forms.Application().Run(new MyForm());
		}
	}
	```

4. In order to run your application, follow [[Running your application]]

[Source Code](https://github.com/picoe/Eto/blob/develop/Samples/Tutorials/Tutorial1/Main.cs)

Next: [[Tutorial 2 Menus & Toolbars]]