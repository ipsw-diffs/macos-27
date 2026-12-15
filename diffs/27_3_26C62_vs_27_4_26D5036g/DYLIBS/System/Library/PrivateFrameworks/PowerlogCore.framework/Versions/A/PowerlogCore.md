## PowerlogCore

> `/System/Library/PrivateFrameworks/PowerlogCore.framework/Versions/A/PowerlogCore`

```diff

-3486.61.3.0.0
-  __TEXT.__text: 0xd54b8
+3486.80.16.0.0
+  __TEXT.__text: 0xd5880
   __TEXT.__objc_methlist: 0x8bf0
   __TEXT.__const: 0x690
-  __TEXT.__cstring: 0x40e5d
-  __TEXT.__oslogstring: 0x7bc6
+  __TEXT.__cstring: 0x40e43
+  __TEXT.__oslogstring: 0x7d8f
   __TEXT.__gcc_except_tab: 0x2160
-  __TEXT.__unwind_info: 0x3d48
+  __TEXT.__unwind_info: 0x3d60
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0x58
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5290
+  __DATA_CONST.__objc_selrefs: 0x5288
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x2b0
   __DATA_CONST.__objc_arraydata: 0x44c28
-  __DATA_CONST.__got: 0x618
+  __DATA_CONST.__got: 0x610
   __AUTH_CONST.__const: 0x3850
-  __AUTH_CONST.__cfstring: 0x69ac0
+  __AUTH_CONST.__cfstring: 0x69aa0
   __AUTH_CONST.__objc_const: 0x9cf8
   __AUTH_CONST.__objc_intobj: 0x4c38
   __AUTH_CONST.__objc_doubleobj: 0x14d0
   __AUTH_CONST.__objc_arrayobj: 0x1020
   __AUTH_CONST.__objc_dictobj: 0xf668
-  __AUTH_CONST.__auth_got: 0xb68
+  __AUTH_CONST.__auth_got: 0xb88
   __AUTH.__objc_data: 0x460
   __DATA.__objc_ivar: 0x70c
   __DATA.__data: 0x440

   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libsystemstats.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 4583
-  Symbols:   8521
-  CStrings:  14707
+  Functions: 4589
+  Symbols:   8523
+  CStrings:  14713
 
Symbols:
+ _fchown
+ _geteuid
+ _getpwnam_r
+ _sysconf
- _NSFileOwnerAccountName
- _objc_msgSend$dictionaryWithObjectsAndKeys:
CStrings:
+ "Not applying requested ownership: fchown failed %{darwin.errno}d"
+ "Not applying requested ownership: fstat failed %{darwin.errno}d"
+ "Not applying requested ownership: open failed %{darwin.errno}d"
+ "Not applying requested ownership: passwd buffer allocation failed"
+ "Not applying requested ownership: unexpected file (mode 0%o links %u uid %u)"
+ "Not applying requested ownership: unknown user (rc %d)"
+ "Received safe log file request from %d"
+ "Submission file not placed at destination '%{public}@': %{public}@"
+ "Submission file not placed at destination '%{public}@': requested owner not applied"
- "Error setting attr %@"
- "Not applying requested ownership: move to submission destination failed: %{public}@"
- "Received safe log file request from %d, %@"
```
