pkggen.exe run failed:

--Stack Trace--
   at Microsoft.CompPlat.PkgBldr.Tools.NativeMethods.IU_FileExists(String strFile)
   at Microsoft.CompPlat.PkgBldr.Tools.LongPathFile.Exists(String path) in C:\Users\Admin\source\repos\WPCT\WPCT\PkgBldr.Tools\Microsoft.CompPlat.PkgBldr.Tools\LongPathFile.cs:line 15
   at Microsoft.CompPlat.PkgBldr.Tools.FileUtils.GetFileVersion(String filepath) in C:\Users\Admin\source\repos\WPCT\WPCT\PkgBldr.Tools\Microsoft.CompPlat.PkgBldr.Tools\FileUtils.cs:line 91
   at Microsoft.CompPlat.PkgBldr.Tools.FileUtils.GetCurrentAssemblyFileVersion() in C:\Users\Admin\source\repos\WPCT\WPCT\PkgBldr.Tools\Microsoft.CompPlat.PkgBldr.Tools\FileUtils.cs:line 100
   at Microsoft.CompPlat.PkgBldr.Tools.CommonUtils.GetCopyrightString() in C:\Users\Admin\source\repos\WPCT\WPCT\PkgBldr.Tools\Microsoft.CompPlat.PkgBldr.Tools\CommonUtils.cs:line 156
   at Microsoft.CompPlat.PkgBldr.Program.Main(String[] args) in C:\Users\Admin\source\repos\WPCT\WPCT\PkgGen\Microsoft.CompPlat.PkgBldr\Program.cs:line 302
--End Stack Trace--
