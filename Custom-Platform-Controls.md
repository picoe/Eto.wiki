Eto.Forms comes with many standard controls, however sometimes you may want to make full use of each platform's abilities, or if you want to re-use platform specific code already written. Custom platform controls can be created for this purpose.

Custom platform controls can have implementations for each platform, and are implemented exactly the way standard Eto.Forms controls are. 

All supportable Eto.Forms controls are registered through the Generator class.  When creating a new Eto.Forms control (custom or not), the Generator looks up the control via it's control interface.  Generators will scan the platform assembly for these controls, however you can also add your own custom controls.

The drawback of creating custom platform controls is that you have to create an implementation of the control for each platform you wish to use it with.

