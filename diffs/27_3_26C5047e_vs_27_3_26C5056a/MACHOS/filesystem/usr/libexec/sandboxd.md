## sandboxd

> `/usr/libexec/sandboxd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__dof_sandboxd`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-3051.60.23.0.1
-  __TEXT.__text: 0x33948
-  __TEXT.__auth_stubs: 0x1610
+3051.61.1.0.0
+  __TEXT.__text: 0x33804
+  __TEXT.__auth_stubs: 0x1600
   __TEXT.__objc_stubs: 0x27a0
   __TEXT.__objc_methlist: 0x10c4
   __TEXT.__const: 0x83b0
-  __TEXT.__cstring: 0x20306
-  __TEXT.__oslogstring: 0x25a2
+  __TEXT.__cstring: 0x202c6
+  __TEXT.__oslogstring: 0x2542
   __TEXT.__objc_classname: 0x233
   __TEXT.__objc_methname: 0x2b60
   __TEXT.__objc_methtype: 0x67e

   __TEXT.__swift5_types: 0x1c
   __TEXT.__swift5_assocty: 0x30
   __TEXT.__dof_sandboxd: 0x2f5
-  __TEXT.__unwind_info: 0xdf0
+  __TEXT.__unwind_info: 0xde8
   __TEXT.__eh_frame: 0x370
   __DATA_CONST.__const: 0x27f0
   __DATA_CONST.__cfstring: 0x84e0

   __DATA_CONST.__objc_intobj: 0x1080
   __DATA_CONST.__objc_arraydata: 0x1388
   __DATA_CONST.__objc_arrayobj: 0xd20
-  __DATA_CONST.__auth_got: 0xb18
+  __DATA_CONST.__auth_got: 0xb10
   __DATA_CONST.__got: 0x328
   __DATA_CONST.__auth_ptr: 0x198
   __DATA.__objc_const: 0x2298

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_DarwinFoundation1.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 994
-  Symbols:   524
-  CStrings:  6043
+  Functions: 993
+  Symbols:   523
+  CStrings:  6038
 
Symbols:
- __os_feature_enabled_impl
CStrings:
+ "Nov 17 2026"
- "FDA_WARNING"
- "Nov 10 2026"
- "TCC"
- "enabling private folder support"
- "failed to set private_folders_enabled sysctl: %{darwin.errno}d"
- "security.mac.sandbox.private_folders_enabled"
```
