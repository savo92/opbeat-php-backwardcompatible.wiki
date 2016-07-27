## Override the error message
In the current version, the error message is only a simple white page with a generic error (which is very not user friendly but will be improved soon). You can have different ways to override it:
* Pass a callable to Opbeat_Initializer::load
* Write your custom error handlers and use the client's helper function

### Pass a callable to Opbeat_Initializer::load
If you want to execute some operations (like override the default error message), you can passa a callable in the second parameter of the function:  
```OpbeatInitializer::load(true, function() {})```  
This callable will be executed at the end of the client's procedure, but before the default error message so you can use ```
exit();```

### Write your custom error handlers and use the client's helper function
If you need to write your own error handlers, you can use the helper functions that Opbeat_Initializer also use as callable when it declare the error handlers.  
First, you need to set the first parameter of Opbeat_Initializer::load as false to prevent the default error handlers' registration.  
Than, you can use Opbeat_Initializer::errorHandler, Opbeat_Initializer::exceptionHandler, Opbeat_Initializer::shutdownHandler in your custom error handlers:

### custom error handler: ```set_error_handler```
So, you declared a callable and you reference it in the first parameter of ```set_error_handler```. To use Opbeat, simply run ```Opbeat_Initializer::errorHandler``` which receives:
* $errNo, contains the level of the error raised, as an integer.
* $errstr, contains the error message, as a string
* $errFile, which contains the filename that the error was raised in, as a string.
* $errLine, which contains the line number the error was raised at, as an integer.
* $errContext, which is only for follow the standard declaration so you MUST pass null.
* $trace, an array that contains the stack trace. You MUST follow the debug_backtrace structure. If you pass null, it will use debug_backtrace (but it wouldn't be very useful)
* $hideDefaultPage, default false, that define if hide or show the default error message. In this situation, you SHOULD set this parameter as true (boolean)

### custom error handler: ```set_exception_handler```
You can declare you own function and set it as the first parameter of ```set_exception_error```. To use Opbeat, run ```Opbeat_Initializer::exceptionHandler```which receives:
* $e, the \\Exception
* $hideDefaultPage, default false, that define if hide or show the default error message. In this situation, you SHOULD set this parameter as true (boolean)

### custom error handler: ```register_shutdown_function```
In some case, set_error_handler wasn't sufficient to handle all the errors. The simplest solution was to declare a register_shutdown_function callback. In this callable, the Opbeat_Initializer only checks if ```error_get_last!==null```. If it isn't null, it only call Opbeat_Initializer::errorHandler.  
You can directly use the static function Opbeat_Initializer::shutdownHandler as the first parameter of ```register_shutdown_function``` or you can run it from your custom register_shutdown_function.  
It only receives:
* $hideDefaultPage, default false, that define if hide or show the default error message. In this situation, you SHOULD set this parameter as true (boolean)