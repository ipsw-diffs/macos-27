## diskimagesiod

> `/usr/libexec/diskimagesiod`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__objc_methtype`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_typeref`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__got`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 598.60.3.0.0
-  __TEXT.__text: 0x203cbc
+  __TEXT.__text: 0x20407c
   __TEXT.__auth_stubs: 0x2580
-  __TEXT.__objc_stubs: 0x6f00
-  __TEXT.__objc_methlist: 0x3d5c
+  __TEXT.__objc_stubs: 0x6f40
+  __TEXT.__objc_methlist: 0x3d74
   __TEXT.__const: 0x17e97
-  __TEXT.__gcc_except_tab: 0x1e240
-  __TEXT.__objc_methname: 0x813e
-  __TEXT.__oslogstring: 0x3c96
-  __TEXT.__cstring: 0x15b6e
+  __TEXT.__gcc_except_tab: 0x1e2d8
+  __TEXT.__objc_methname: 0x8192
+  __TEXT.__oslogstring: 0x3cc7
+  __TEXT.__cstring: 0x15b7c
   __TEXT.__objc_classname: 0x6e0
   __TEXT.__objc_methtype: 0x2ca7
   __TEXT.__constg_swiftt: 0x60

   __TEXT.__unwind_info: 0x10f80
   __TEXT.__eh_frame: 0xf0
   __DATA_CONST.__const: 0x3aed0
-  __DATA_CONST.__cfstring: 0x54c0
+  __DATA_CONST.__cfstring: 0x54e0
   __DATA_CONST.__objc_classlist: 0x268
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x60

   __DATA_CONST.__auth_got: 0x12d8
   __DATA_CONST.__got: 0x718
   __DATA_CONST.__auth_ptr: 0x50
-  __DATA.__objc_const: 0x5f20
-  __DATA.__objc_selrefs: 0x20b0
-  __DATA.__objc_ivar: 0x340
+  __DATA.__objc_const: 0x5f50
+  __DATA.__objc_selrefs: 0x20c0
+  __DATA.__objc_ivar: 0x344
   __DATA.__objc_data: 0x1890
   __DATA.__data: 0xe40
   __DATA.__bss: 0x250

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 12058
+  Functions: 12060
   Symbols:   850
-  CStrings:  4366
+  CStrings:  4371
 
CStrings:
+ "%.*s: Not a pstack (cannot open input, errno=%d)"
+ "T@\"FileLocalXPC\",&,N,V_pstackBackend"
+ "_pstackBackend"
+ "pstackBackend"
+ "setPstackBackend:"
```
