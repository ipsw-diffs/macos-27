## IconFoundation

> `/System/Library/PrivateFrameworks/IconFoundation.framework/Versions/A/IconFoundation`

```diff

-793.2.6.0.0
-  __TEXT.__text: 0x398c8
-  __TEXT.__objc_methlist: 0x31ec
+793.2.7.0.0
+  __TEXT.__text: 0x39c74
+  __TEXT.__objc_methlist: 0x322c
   __TEXT.__cstring: 0x12403
   __TEXT.__const: 0x9a8
   __TEXT.__oslogstring: 0xcb9

   __TEXT.__swift5_fieldmd: 0xb0
   __TEXT.__swift5_types: 0x2c
   __TEXT.__gcc_except_tab: 0xdc
-  __TEXT.__unwind_info: 0x12d0
+  __TEXT.__unwind_info: 0x12e0
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1f88
+  __DATA_CONST.__objc_selrefs: 0x1fc8
   __DATA_CONST.__objc_superrefs: 0x120
   __DATA_CONST.__objc_arraydata: 0x18
   __DATA_CONST.__got: 0x3d0
   __AUTH_CONST.__const: 0xb38
   __AUTH_CONST.__cfstring: 0x1b60
-  __AUTH_CONST.__objc_const: 0x4e38
+  __AUTH_CONST.__objc_const: 0x4e68
   __AUTH_CONST.__objc_intobj: 0x18
   __AUTH_CONST.__objc_arrayobj: 0x48
   __AUTH_CONST.__auth_got: 0x7d0
-  __DATA.__objc_ivar: 0x34c
+  __DATA.__objc_ivar: 0x350
   __DATA.__data: 0xd8
   __DATA.__crash_info: 0x148
   __DATA.__bss: 0x288

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 1565
-  Symbols:   3193
+  Functions: 1570
+  Symbols:   3205
   CStrings:  2839
 
Symbols:
+ +[IFBundle containedBundleWithURL:]
+ -[IFBundle initWithURL:restrictingResourcesToBundle:]
+ -[IFBundle restrictsResourcesToBundle]
+ -[IFBundle setRestrictsResourcesToBundle:]
+ -[NSURL(IconFoundationAdditions) _IF_isContainedInDirectory:]
+ _OBJC_IVAR_$_IFBundle._restrictsResourcesToBundle
+ _objc_msgSend$URLByResolvingSymlinksInPath
+ _objc_msgSend$_IF_isContainedInDirectory:
+ _objc_msgSend$arrayWithCapacity:
+ _objc_msgSend$getRelationship:ofDirectoryAtURL:toItemAtURL:error:
+ _objc_msgSend$initWithURL:restrictingResourcesToBundle:
+ _objc_msgSend$restrictsResourcesToBundle
Functions:
+ +[IFBundle containedBundleWithURL:]
+ -[IFBundle initWithURL:restrictingResourcesToBundle:]
~ -[IFBundle URLForResource:withExtension:subdirectory:] : 48 -> 224
~ -[IFBundle URLsForResourcesWithExtension:subdirectory:] : 44 -> 468
+ -[IFBundle restrictsResourcesToBundle]
+ -[IFBundle setBundle:]
+ -[NSURL(IconFoundationAdditions) _IF_isContainedInDirectory:]
```
