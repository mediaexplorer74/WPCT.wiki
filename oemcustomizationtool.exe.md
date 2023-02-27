## About

[OCT|InputParameters.Usage()]: 

OemCustomizationTool.exe: Generates customization packages.

## Usage

fatal error : ------

fatal error : OemCustomizationTool.exe     <Customization File> <Config File Directory> [/output=Output Directory] 

fatal error :         [/version=Version String] [/warnOnMappingNotFound] [/diagnostic]

fatal error :         

fatal error : Parameters:

fatal error : -----------

fatal error : <Customization File>       Required. The path to the Customization XML file. 

fatal error :                            If drawing from multiple sources, this file must 

fatal error :                            include the other Customization XMLs. If a 

fatal error :                            customization is repeated in multiple files in the 

fatal error :                            include hierarchy, the last one in the hierarchy wins.

fatal error :                            Environment variables should be quoted with the percent 

fatal error :                            sign character, e.g., %CUSTOM_PATH%.

fatal error : 	

fatal error : <Config File Directory>    Required. The path to the directory which contains Config 

fatal error :                            XML files. All *.xml files in this directory are processed. 

fatal error :                            Mappings specified in config files must be unique, i.e., if 

fatal error :                            a mapping appears more than once, an exception is thrown.

fatal error :                            Environment variables should be quoted with the percent 

fatal error :                            sign character, e.g., %CUSTOM_PATH%.

fatal error :                            

fatal error : /output=Output Directory   Optional. The path to the directory where the output package(s)

fatal error :                            should be saved. Default location is present working directory.

fatal error :                            Environment variables should be quoted with the percent 

fatal error :                            sign character, e.g., %CUSTOM_PATH%.

fatal error :                            

fatal error : /version=Version String    Optional. Specifies the version of the package using the format 

fatal error :                            "<major>.<minor>.<hotfix>.<build>". Default is "0.0.0.0".

fatal error :                            

fatal error : /warnOnMappingNotFound     Optional. If a setting in the CustomizationXML does not have a 

fatal error :                            corresponding mapping in the ConfigXML, the tool will raise an 

fatal error :                            exception and stop processing by default. If this option is 

fatal error :                            specified, the tool will issue a warning and continue processing.

fatal error :                            

fatal error : /diagnostic                Optional. Enable verbose debugging messages to console. Default 

fatal error :                            is disabled.

fatal error : [OCT|Program.Main()]: Exiting. Try again with the expected parameters.

