## com.apple.PassKitUIXPCService

> `/System/Library/PrivateFrameworks/PassKitUI.framework/Versions/Current/XPCServices/com.apple.PassKitUIXPCService.xpc/Contents/MacOS/com.apple.PassKitUIXPCService`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

-388.0.0.0.0
-  __TEXT.__text: 0x2484
+388.1.0.0.0
+  __TEXT.__text: 0x2654
   __TEXT.__auth_stubs: 0x300
   __TEXT.__objc_stubs: 0x8c0
   __TEXT.__objc_methlist: 0x374
-  __TEXT.__const: 0x68
-  __TEXT.__cstring: 0x3dd
-  __TEXT.__oslogstring: 0x261
+  __TEXT.__const: 0x70
+  __TEXT.__cstring: 0x406
+  __TEXT.__oslogstring: 0x25c
   __TEXT.__objc_classname: 0x3c
   __TEXT.__objc_methtype: 0x263
   __TEXT.__objc_methname: 0xcce
-  __TEXT.__unwind_info: 0x118
-  __DATA_CONST.__const: 0x180
-  __DATA_CONST.__cfstring: 0x280
+  __TEXT.__unwind_info: 0x130
+  __DATA_CONST.__const: 0x1b0
+  __DATA_CONST.__cfstring: 0x2a0
   __DATA_CONST.__objc_classlist: 0x10
   __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8

   - /System/Library/PrivateFrameworks/PassKitCore.framework/Versions/A/PassKitCore
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 46
-  Symbols:   91
-  CStrings:  211
+  Functions: 51
+  Symbols:   96
+  CStrings:  213
 
Symbols:
+ _PKPassKitUIXPCServiceAddEntitlement
+ _PKPassKitUIXPCServiceAddSilentlyEntitlement
+ _PKPassKitUIXPCServiceIsEntitled
+ _PKPassKitUIXPCServicePeerIsEntitled
+ _PKPassKitUIXPCServiceTaskIsEntitled
CStrings:
+ "@16@?0@\"NSString\"8"
+ "[PassKitUIXPCService] failed to read entitlement %{public}@: %{public}@"
+ "com.apple.passes.add"
- "[PassKitUIXPCService] failed to read entitlement for peer pid %d: %{public}@"
```
