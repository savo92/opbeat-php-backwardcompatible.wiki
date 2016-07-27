## Installation
To install opbeat-php-backwardcompatible:  
1. Clone this repository  
2. Include opbeat-php-backwardcompatible/opbeat.php ```require_once '/path/to/opbeat-php-backwardcompatible/opbeat.php'```  
3. Define the configuration constants:  
    * OPBEATOPT_ORGANIZATION_ID (required, you can fin it in the Opbeat App settings)  
    * OPBEATOPT_APP_ID (required, you can fin it in the Opbeat App settings)  
    * OPBEATOPT_SECRET_TOKEN (required, you can fin it in the Opbeat App settings)  
    * OPBEATOPT_PROJECT_ABS_PATH (optional, highly suggested, reduce the absolute file name of a file in the relative file name. Provide it to see the advance trace in the Opbeat dashboard)  
4. Run Opbeat_Initializer::load ```Opbeat_Initializer::load()```  


## Basic usage
If you follow the instructions above, the plugin will automatic set the properly function to catch errors:
* set_error_handler (callable Opbeat_Initializer::errorHandler)
* set_exception_handler (callable Opbeat_Initializer::exceptionHandler)
* register_shutdown_function (callable Opbeat_Initializer::shutdownHandler)

please note that the system will die with a generic error message (but you can override it - see MISSING_LINK)