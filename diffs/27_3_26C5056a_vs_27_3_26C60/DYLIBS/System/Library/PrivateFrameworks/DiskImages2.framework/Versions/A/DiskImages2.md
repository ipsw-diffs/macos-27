## DiskImages2

> `/System/Library/PrivateFrameworks/DiskImages2.framework/Versions/A/DiskImages2`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`

```diff

 598.60.3.0.0
-  __TEXT.__text: 0x1fe344
-  __TEXT.__objc_methlist: 0x3e84
+  __TEXT.__text: 0x1fe704
+  __TEXT.__objc_methlist: 0x3e9c
   __TEXT.__const: 0x17a1a
-  __TEXT.__gcc_except_tab: 0x1cda8
+  __TEXT.__gcc_except_tab: 0x1ce40
   __TEXT.__cstring: 0x15298
-  __TEXT.__oslogstring: 0x277a
+  __TEXT.__oslogstring: 0x27ab
   __TEXT.__ustring: 0x13c
   __TEXT.__constg_swiftt: 0x60
   __TEXT.__swift5_typeref: 0x58

   __DATA_CONST.__objc_protolist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x10
-  __DATA_CONST.__objc_selrefs: 0x20b8
+  __DATA_CONST.__objc_selrefs: 0x20c8
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x208
   __DATA_CONST.__objc_arraydata: 0x100
   __DATA_CONST.__got: 0x768
   __AUTH_CONST.__const: 0x3a308
-  __AUTH_CONST.__cfstring: 0x55e0
-  __AUTH_CONST.__objc_const: 0x61d0
+  __AUTH_CONST.__cfstring: 0x5600
+  __AUTH_CONST.__objc_const: 0x6200
   __AUTH_CONST.__weak_auth_got: 0x30
   __AUTH_CONST.__objc_intobj: 0x78
   __AUTH_CONST.__objc_arrayobj: 0x60

   __AUTH_CONST.__auth_got: 0x1268
   __AUTH.__objc_data: 0x1890
   __AUTH.__data: 0x68
-  __DATA.__objc_ivar: 0x33c
+  __DATA.__objc_ivar: 0x340
   __DATA.__data: 0xc58
   __DATA.__common: 0x19
   __DATA.__bss: 0x248

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 12240
-  Symbols:   20183
-  CStrings:  2440
+  Functions: 12242
+  Symbols:   20188
+  CStrings:  2442
 
Symbols:
+ -[DIBaseParams pstackBackend]
+ -[DIBaseParams setPstackBackend:]
+ _OBJC_IVAR_$_DIBaseParams._pstackBackend
+ _objc_msgSend$pstackBackend
+ _objc_msgSend$setPstackBackend:
CStrings:
+ "%.*s: Not a pstack (cannot open input, errno=%d)"
+ "pstackBackend"
```
