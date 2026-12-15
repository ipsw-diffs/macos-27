## systemstats

> `/usr/sbin/systemstats`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_doubleobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-515.40.2.0.0
-  __TEXT.__text: 0xc82a8
-  __TEXT.__auth_stubs: 0x1700
-  __TEXT.__objc_stubs: 0xc4e0
+515.80.2.0.0
+  __TEXT.__text: 0xc8490
+  __TEXT.__auth_stubs: 0x1710
+  __TEXT.__objc_stubs: 0xc540
   __TEXT.__objc_methlist: 0xbd80
   __TEXT.__const: 0x14c8
-  __TEXT.__cstring: 0x104e5
-  __TEXT.__objc_methname: 0x13ced
+  __TEXT.__cstring: 0x10513
+  __TEXT.__objc_methname: 0x13d1f
   __TEXT.__objc_classname: 0xbae
   __TEXT.__objc_methtype: 0x23d0
   __TEXT.__gcc_except_tab: 0x14f4
-  __TEXT.__oslogstring: 0x757
-  __TEXT.__unwind_info: 0x27c0
+  __TEXT.__oslogstring: 0x81a
+  __TEXT.__unwind_info: 0x27c8
   __TEXT.__eh_frame: 0x50
   __DATA_CONST.__const: 0x6870
-  __DATA_CONST.__cfstring: 0xe980
+  __DATA_CONST.__cfstring: 0xe9a0
   __DATA_CONST.__objc_classlist: 0x598
   __DATA_CONST.__objc_catlist: 0x20
   __DATA_CONST.__objc_protolist: 0x38

   __DATA_CONST.__objc_arrayobj: 0xea0
   __DATA_CONST.__objc_doubleobj: 0x1e0
   __DATA_CONST.__objc_dictobj: 0x50
-  __DATA_CONST.__auth_got: 0xb90
+  __DATA_CONST.__auth_got: 0xb98
   __DATA_CONST.__got: 0x390
   __DATA_CONST.__auth_ptr: 0x18
   __DATA.__objc_const: 0x14c40
-  __DATA.__objc_selrefs: 0x4d70
+  __DATA.__objc_selrefs: 0x4d88
   __DATA.__objc_ivar: 0xf6c
   __DATA.__objc_data: 0x37f0
   __DATA.__data: 0xfa0

   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libsysmon.dylib
   - /usr/lib/libsystemstats.dylib
-  Functions: 4766
-  Symbols:   470
-  CStrings:  7047
+  Functions: 4767
+  Symbols:   471
+  CStrings:  7053
 
Symbols:
+ _csops_audittoken
CStrings:
+ "auditToken"
+ "com.apple.private.systemstats.analysis-client"
+ "processIdentifier"
+ "systemstats: csops_audittoken failed for XPC peer pid=%d: %{darwin.errno}d"
+ "systemstats: rejecting unauthorized XPC peer pid=%d (missing '%{public}@' entitlement and not an Apple platform binary)"
+ "valueForEntitlement:"
```
