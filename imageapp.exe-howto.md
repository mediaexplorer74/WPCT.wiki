## Usage

imageapp OutputFile [OEMInputXML] [/OEMCustomizationXML:x] [/OEMCustomizationPPKG:x] [/OEMVersion:x] [MSPackageRoot] [/UpdateInputXML:x] [[+|-]FormatDPP] [[+|-]StrictSettingPolicies] [[+|-]SkipImageCreation] [[+|-]RandomizeGptIDs] [[+|-]ShowDebugMessages] [/CPUType:x] [/BSPProductName:x] [/?]

  OutputFile            The path to the image to be created\modified. Values:
                         free text
  [OEMInputXML]          Path to the OEM Input XML file. Values: free text;
                         default= 
  [/OEMCustomizationXML] Path to the OEM Customization XML file. Values: free
                         text; default= 
  [/OEMCustomizationPPKG] Path to the OEM Customization PPKG file. Values: free
                         text; default= 
  [/OEMVersion]          Version to use for OEM inputs such as customizations.
                         e.g. <major>.<minor>.<submajor>.<subminor>. Values:
                         free text; default= 
  [MSPackageRoot]        Path to the Microsoft Package files root. Only used
                         when OEM Input XML. Values: free text; default= 
  [/UpdateInputXML]      Path to update input file file. Values: free text;
                         default= 
  [FormatDPP]            Formats DPP partition. Values: precede by [+] or [-];
                         default= False
  [StrictSettingPolicies] Causes settings without policies to produce errors.
                         Values: precede by [+] or [-]; default= False
  [SkipImageCreation]    Generates the OEM Customization packages without
                         generating the full image. Values: precede by [+] or
                         [-]; default= False
  [RandomizeGptIDs]      Randomizes the GPT Disk and Partiton IDs for imaging. 
                         Needed to run ImageApp in parallel. Values: precede by
                         [+] or [-]; default= False
  [ShowDebugMessages]    Show additional debug messages. Values: precede by [+]
                         or [-]; default= False
  [/CPUType]             Specify target CPU type of x86, ARM, ARM64 or AMD64.
                         Values: {arm|x86|arm64|amd64|nothing}; default=
                         nothing
  [/BSPProductName]      Product name which overrides BSP targeting. Values:
                         free text; default= 
  [/?]                   Displays this usage string


## Work

Microsoft (C) imageapp 1.0.0.0

Required parameter 'OutputFile' was not assigned a value

ImageApp: Error log can be found at ''.
