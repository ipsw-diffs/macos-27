## deleted

> `/System/Library/PrivateFrameworks/CacheDelete.framework/deleted`

### Sections with Same Size but Changed Content

- `__TEXT.__gcc_except_tab`
- `__TEXT.__cstring`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-904.60.1.0.1
-  __TEXT.__text: 0x5c878
+904.80.1.0.1
+  __TEXT.__text: 0x5ca4c
   __TEXT.__auth_stubs: 0xe50
-  __TEXT.__objc_stubs: 0x6840
-  __TEXT.__objc_methlist: 0x2f6c
+  __TEXT.__objc_stubs: 0x6860
+  __TEXT.__objc_methlist: 0x2f7c
   __TEXT.__const: 0x180
   __TEXT.__gcc_except_tab: 0x2738
   __TEXT.__cstring: 0x4619
-  __TEXT.__objc_methname: 0x7c89
+  __TEXT.__objc_methname: 0x7ca4
   __TEXT.__oslogstring: 0xa28d
   __TEXT.__objc_classname: 0x3fb
   __TEXT.__objc_methtype: 0xeab
-  __TEXT.__unwind_info: 0x1080
+  __TEXT.__unwind_info: 0x1088
   __DATA_CONST.__const: 0x1ed8
   __DATA_CONST.__cfstring: 0x47c0
   __DATA_CONST.__objc_classlist: 0x120

   __DATA_CONST.__got: 0x2b0
   __DATA_CONST.__auth_ptr: 0x8
   __DATA.__objc_const: 0x4910
-  __DATA.__objc_selrefs: 0x1f10
+  __DATA.__objc_selrefs: 0x1f18
   __DATA.__objc_ivar: 0x38c
   __DATA.__objc_data: 0xb40
   __DATA.__data: 0x4e8

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 1309
-  Symbols:   3014
-  CStrings:  3111
+  Functions: 1310
+  Symbols:   3015
+  CStrings:  3112
 
Symbols:
+ +[CacheDeleteAnalytics allBundlesHaveApplePrefix:]
+ GCC_except_table72
+ _objc_msgSend$allBundlesHaveApplePrefix:
- GCC_except_table65
- GCC_except_table71
Functions:
+ +[CacheDeleteAnalytics allBundlesHaveApplePrefix:]
~ +[CacheDeleteAnalytics appStatsBatchForFairPurgeResult:purgeAttempt:] : 3028 -> 3140
~ -[CacheDeleteFairPurgeOperation executeSecondPhase:] : 4292 -> 4312
CStrings:
+ "allBundlesHaveApplePrefix:"
```
