## PackageKit

> `/System/Library/PrivateFrameworks/PackageKit.framework/Versions/A/PackageKit`

```diff

-1525.60.3.0.0
-  __TEXT.__text: 0x8aa60
+1525.80.4.0.0
+  __TEXT.__text: 0x8ab38
   __TEXT.__objc_methlist: 0x7b9c
   __TEXT.__const: 0x390
   __TEXT.__constg_swiftt: 0x188

   __TEXT.__swift5_reflstr: 0x21
   __TEXT.__swift5_fieldmd: 0x5c
   __TEXT.__swift5_types: 0x8
-  __TEXT.__cstring: 0x12eeb
+  __TEXT.__cstring: 0x12fae
   __TEXT.__gcc_except_tab: 0x1690
   __TEXT.__oslogstring: 0x39
   __TEXT.__dof_PackageKi: 0x1ba4

   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
-  Functions: 2895
-  Symbols:   7585
-  CStrings:  2170
+  Functions: 2896
+  Symbols:   7586
+  CStrings:  2172
 
Symbols:
+ _PKSIPCurrentProcessHasInstallerFlag
Functions:
~ -[PKInstallRequest encodeWithCoder:] : 1220 -> 1244
~ -[PKInstallRequest initWithCoder:] : 1988 -> 2016
+ _PKSIPCurrentProcessHasInstallerFlag
~ -[PKRunPackageScriptInstallOperation _runPackageScript:packageSpecifier:component:scriptName:error:] : 1888 -> 1904
CStrings:
+ "PackageKit: Cannot determine if the current process holds CS_INSTALLER. csops() failed. %s"
+ "PackageKit: Recursive install request in a CS_INSTALLER process; not running script as a child process."
```
