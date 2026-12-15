## clocksyncd

> `/usr/libexec/clocksyncd`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`
- `__TEXT.__gcc_except_tab`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-1510.9.0.0.0
-  __TEXT.__text: 0x3da4c
+1530.1.0.0.0
+  __TEXT.__text: 0x3db5c
   __TEXT.__auth_stubs: 0xbf0
   __TEXT.__objc_stubs: 0x5a80
-  __TEXT.__objc_methlist: 0x368c
+  __TEXT.__objc_methlist: 0x36a4
   __TEXT.__const: 0x139
   __TEXT.__cstring: 0x2c6e
   __TEXT.__oslogstring: 0x5c92
   __TEXT.__gcc_except_tab: 0x1ac4
-  __TEXT.__objc_methname: 0x91b0
+  __TEXT.__objc_methname: 0x91f9
   __TEXT.__objc_classname: 0x508
-  __TEXT.__objc_methtype: 0x1925
-  __TEXT.__unwind_info: 0x1670
+  __TEXT.__objc_methtype: 0x193e
+  __TEXT.__unwind_info: 0x1680
   __DATA_CONST.__const: 0xaa0
   __DATA_CONST.__cfstring: 0x1f80
   __DATA_CONST.__objc_classlist: 0x168

   __DATA_CONST.__got: 0x288
   __DATA_CONST.__auth_ptr: 0x110
   __DATA.__objc_const: 0x6a28
-  __DATA.__objc_selrefs: 0x1da8
+  __DATA.__objc_selrefs: 0x1db8
   __DATA.__objc_ivar: 0x514
   __DATA.__objc_data: 0xe10
   __DATA.__data: 0x5a8

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 1573
+  Functions: 1576
   Symbols:   263
-  CStrings:  2491
+  CStrings:  2495
 
CStrings:
+ "1530.1"
+ "@24@0:8S16B20"
+ "B20@0:8S16"
+ "portWithPortNumber:waitForRegistration:"
+ "waitForRegistrationOfPortNumber:"
- "1510.9"
```
