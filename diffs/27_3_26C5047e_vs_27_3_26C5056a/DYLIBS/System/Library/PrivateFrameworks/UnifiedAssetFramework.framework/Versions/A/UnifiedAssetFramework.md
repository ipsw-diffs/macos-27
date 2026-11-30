## UnifiedAssetFramework

> `/System/Library/PrivateFrameworks/UnifiedAssetFramework.framework/Versions/A/UnifiedAssetFramework`

```diff

-3610.12.1.0.0
-  __TEXT.__text: 0x7e0d8
-  __TEXT.__objc_methlist: 0x3688
+3610.12.3.0.0
+  __TEXT.__text: 0x7e40c
+  __TEXT.__objc_methlist: 0x36a0
   __TEXT.__const: 0x1a8
   __TEXT.__constg_swiftt: 0x48
   __TEXT.__swift5_typeref: 0x67
   __TEXT.__swift5_reflstr: 0x9
   __TEXT.__swift5_fieldmd: 0x1c
-  __TEXT.__cstring: 0xb832
-  __TEXT.__oslogstring: 0xf4ba
+  __TEXT.__cstring: 0xb891
+  __TEXT.__oslogstring: 0xf524
   __TEXT.__swift5_types: 0x4
   __TEXT.__gcc_except_tab: 0xe34
-  __TEXT.__unwind_info: 0x1640
+  __TEXT.__unwind_info: 0x1648
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_classlist: 0x1b0
   __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2650
+  __DATA_CONST.__objc_selrefs: 0x2660
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0xf0
   __DATA_CONST.__objc_arraydata: 0x128

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 1524
-  Symbols:   3768
-  CStrings:  2165
+  Functions: 1526
+  Symbols:   3772
+  CStrings:  2169
 
Symbols:
+ +[UAFCommonUtilities acquireRunningBoardAssertion:]
+ +[UAFCommonUtilities releaseRunningBoardAssertion:]
+ _objc_msgSend$acquireRunningBoardAssertion:
+ _objc_msgSend$releaseRunningBoardAssertion:
CStrings:
+ "%s Error invalidating RB assertion: %{public}@"
+ "%s Unable to acquire RB assertion '%{public}@': %{public}@"
+ "+[UAFCommonUtilities acquireRunningBoardAssertion:]"
+ "+[UAFCommonUtilities releaseRunningBoardAssertion:]"
+ "UAF asset set lock"
+ "UAFAssetAccess"
- "FinishTaskUninterruptable"
- "com.apple.common"
```
