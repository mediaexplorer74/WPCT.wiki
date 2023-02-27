## How-to

WPTCEditorV2 adds the "FoAllJobs" tag to all of the <RemoteFile> nodes for Test Central dep.xml files. Logs of all edited files at C:\WPTCEditorLog.txt

## Usage: 
       
       WPTCEditorV2 -tags [FileName]

       WPTCEditorV2 -tagsfullinstall [PackagePath]

[FileName] Path of the dep.xml file to be edited.

   Values: free text

   Default=

[PackagePath] Path to the package root folder that contains dep.xml files.

   Values: free text

   Default="C:\Program Files (x86)\Windows Phone Blue Test Central Test Content\Packages\PreBuilt

## Examples: 

WPTCEditorV2 -tags "C:\TCDep\Microsoft.Phone.Test.DU.dep.xml"

          WPTCEditorV2 -tagsfullinstall

          WPTCEditorV2 -tagsfullinstall "C:\Program Files (x86)\Windows Phone Blue Test Central Test Content\Packages\PreBuilt"
