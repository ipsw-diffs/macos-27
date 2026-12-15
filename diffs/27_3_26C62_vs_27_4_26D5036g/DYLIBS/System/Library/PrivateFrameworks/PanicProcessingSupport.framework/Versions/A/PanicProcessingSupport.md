## PanicProcessingSupport

> `/System/Library/PrivateFrameworks/PanicProcessingSupport.framework/Versions/A/PanicProcessingSupport`

```diff

-41.60.3.0.0
-  __TEXT.__text: 0xd300
+41.80.5.0.0
+  __TEXT.__text: 0xcf04
   __TEXT.__objc_methlist: 0x834
-  __TEXT.__const: 0x198
-  __TEXT.__cstring: 0x155a
-  __TEXT.__oslogstring: 0xc75
+  __TEXT.__const: 0x168
+  __TEXT.__cstring: 0x156a
+  __TEXT.__oslogstring: 0xce5
   __TEXT.__gcc_except_tab: 0x118
-  __TEXT.__swift5_typeref: 0x66
-  __TEXT.__constg_swiftt: 0x138
+  __TEXT.__swift5_typeref: 0x43
+  __TEXT.__constg_swiftt: 0x130
   __TEXT.__swift5_reflstr: 0x1a
   __TEXT.__swift5_fieldmd: 0x1c
   __TEXT.__swift5_types: 0x8
-  __TEXT.__unwind_info: 0x3f0
-  __TEXT.__eh_frame: 0xe0
+  __TEXT.__unwind_info: 0x3d8
+  __TEXT.__eh_frame: 0xa8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_classlist: 0x40
   __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x718
+  __DATA_CONST.__objc_selrefs: 0x738
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x38
-  __DATA_CONST.__objc_arraydata: 0x148
-  __DATA_CONST.__got: 0x1d8
+  __DATA_CONST.__objc_arraydata: 0x118
+  __DATA_CONST.__got: 0x1e0
   __AUTH_CONST.__const: 0xf8
-  __AUTH_CONST.__cfstring: 0x20c0
-  __AUTH_CONST.__objc_const: 0x1138
+  __AUTH_CONST.__cfstring: 0x20e0
+  __AUTH_CONST.__objc_const: 0x1190
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH_CONST.__objc_intobj: 0x60
-  __AUTH_CONST.__objc_dictobj: 0x118
-  __AUTH_CONST.__auth_got: 0x3e8
-  __AUTH.__objc_data: 0x3a0
+  __AUTH_CONST.__objc_dictobj: 0xa0
+  __AUTH_CONST.__auth_got: 0x3d8
+  __AUTH.__objc_data: 0x398
   __AUTH.__data: 0x28
-  __DATA.__objc_ivar: 0x124
-  __DATA.__data: 0x1a0
+  __DATA.__objc_ivar: 0x130
+  __DATA.__data: 0x180
   __DATA.__bss: 0x20
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 278
-  Symbols:   571
-  CStrings:  343
+  Functions: 276
+  Symbols:   579
+  CStrings:  346
 
Symbols:
+ -[PanicReport isPlaneReport]
+ -[PanicReport resolveLocalDeviceInfo]
+ GCC_except_table45
+ _NSStringFromClass
+ _OBJC_CLASS_$_NSArray
+ _OBJC_CLASS_$_NSJSONSerialization
+ _OBJC_IVAR_$_PanicReport._localDeviceInfo
+ _OBJC_IVAR_$_PanicReport._localDeviceInfoResolved
+ _OBJC_IVAR_$_PanicReport._srouteID
+ _objc_msgSend$arrayWithObjects:count:
+ _objc_msgSend$dictionary
+ _objc_msgSend$isPlaneReport
+ _objc_msgSend$isValidJSONObject:
+ _objc_msgSend$resolveLocalDeviceInfo
- GCC_except_table43
- _objc_msgSend$deleteBootArgDumppanic
- _swift_arrayInitWithCopy
- _symbolic SaySSG
- _symbolic _____ySSG s23_ContiguousArrayStorageC
- _symbolic _____y______pG s23_ContiguousArrayStorageC s7CVarArgP
CStrings:
+ "%08X-%016llX"
+ "%llX"
+ "Embedded panic data could not be parsed; see the notes field in the full panic report for details."
+ "Skipping crashlog container entry of unexpected class %{public}@"
+ "Skipping crashlog container entry that is not valid JSON"
+ "UDID"
+ "plane report: omitting all local device information"
+ "plane report: skipping Biome donation"
- "%llx"
- "CrashlogContainer"
- "deleteBootArgDumppanic: no-op in default implementation"
- "embedded panic data was failed to be parsed from panic buffer, check notes for more details"
- "failed to delete dumppanic in boot-args"
```
