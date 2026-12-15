## authd

> `/System/Library/Frameworks/Security.framework/Versions/Current/XPCServices/authd.xpc/Contents/MacOS/authd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-62460.61.3.0.0
-  __TEXT.__text: 0x27440
-  __TEXT.__auth_stubs: 0x1390
+62460.80.43.0.0
+  __TEXT.__text: 0x27968
+  __TEXT.__auth_stubs: 0x13d0
   __TEXT.__lazy_helpers: 0x63c
   __TEXT.__objc_stubs: 0xc40
   __TEXT.__objc_methlist: 0x154
-  __TEXT.__const: 0xb10
-  __TEXT.__cstring: 0x331c
-  __TEXT.__oslogstring: 0x4f27
+  __TEXT.__const: 0xb20
+  __TEXT.__cstring: 0x3388
+  __TEXT.__oslogstring: 0x50ab
   __TEXT.__dlopen_cstrs: 0x5d
-  __TEXT.__gcc_except_tab: 0xd6c
+  __TEXT.__gcc_except_tab: 0xd98
   __TEXT.__objc_methname: 0x9eb
   __TEXT.__objc_classname: 0xf
   __TEXT.__objc_methtype: 0x140
-  __TEXT.__unwind_info: 0x818
-  __DATA_CONST.__const: 0x2528
-  __DATA_CONST.__cfstring: 0x1220
+  __TEXT.__unwind_info: 0x830
+  __DATA_CONST.__const: 0x25f0
+  __DATA_CONST.__cfstring: 0x1320
   __DATA_CONST.__objc_classlist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_superrefs: 0x8

   __DATA_CONST.__objc_arraydata: 0x18
   __DATA_CONST.__objc_arrayobj: 0x18
   __DATA_CONST.__objc_dictobj: 0x28
-  __DATA_CONST.__auth_got: 0x9d8
-  __DATA_CONST.__got: 0x198
+  __DATA_CONST.__auth_got: 0x9f8
+  __DATA_CONST.__got: 0x190
   __DATA_CONST.__auth_ptr: 0x20
   __DATA.__objc_const: 0x230
   __DATA.__objc_selrefs: 0x320

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
-  Functions: 477
-  Symbols:   399
-  CStrings:  1108
+  Functions: 485
+  Symbols:   402
+  CStrings:  1118
 
Symbols:
+ _CFArrayCreate
+ _CFStringHasPrefix
+ _SecTaskCopyValuesForEntitlements
+ _SecTaskCreateWithAuditToken
+ _SecTaskEntitlementsValidated
- _CFDictionaryCreateCopy
- _kSecCodeInfoEntitlementsDict
CStrings:
+ "Client '%{public}s' [%d] is not allowed to evaluate login right '%{public}s' (engine %llu)"
+ "Creator of authorization has uid == 0, caller has euid %u and real uid %u, the restriction would deny right %{public}s (engine %llu)"
+ "FirstRunKey"
+ "Missing sheet context for non-root client (engine %llu)"
+ "Rule deny, creator or client of authorization is not signed by Apple (engine %llu)"
+ "allowRootImpact"
+ "com.apple.loginwindowLite"
+ "com.apple.private."
+ "engine %llu: extra flags are ommited as creator or client is not signed by Apple"
+ "server: AuthorizationRightSet not allowed to set mechanisms without privilege. (denied)"
+ "system.login.done"
+ "system.login.fus"
- "Rule deny, creator of authorization is not signed by Apple (engine %llu)"
- "engine %llu: extra flags are ommited as creator is not signed by Apple"
```
