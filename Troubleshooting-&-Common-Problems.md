When troubleshooting errors in Eto.Forms, be sure to check the inner exception(s).  You can do this by adding `$exception.GetBaseException()` to the watch window after an exception is thrown.


### Problem: WPF platform does not run, but other platforms do  
**Exception thrown**: Eto.HandlerInvalidException: Could not create instance of type Eto.Forms.IForm  
**Base exception**: InvalidOperationException: The calling thread must be STA, because many UI components require this.  
**Solution**: Add [STAThread] to your Main() method  


