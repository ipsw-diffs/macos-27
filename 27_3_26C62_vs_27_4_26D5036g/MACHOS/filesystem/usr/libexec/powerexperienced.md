## powerexperienced

> `/usr/libexec/powerexperienced`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

-182.60.3.0.0
-  __TEXT.__text: 0x16f0c
+182.80.2.0.0
+  __TEXT.__text: 0x16f8c
   __TEXT.__auth_stubs: 0x520
   __TEXT.__objc_stubs: 0x3020
   __TEXT.__objc_methlist: 0x1ff4
   __TEXT.__const: 0x138
-  __TEXT.__cstring: 0x11e9
+  __TEXT.__cstring: 0x1206
   __TEXT.__objc_methname: 0x38ef
   __TEXT.__oslogstring: 0x2869
   __TEXT.__objc_classname: 0x347

   __TEXT.__gcc_except_tab: 0x38
   __TEXT.__unwind_info: 0x7e8
   __DATA_CONST.__const: 0x888
-  __DATA_CONST.__cfstring: 0x1300
+  __DATA_CONST.__cfstring: 0x1320
   __DATA_CONST.__objc_classlist: 0xd0
   __DATA_CONST.__objc_protolist: 0x58
   __DATA_CONST.__objc_imageinfo: 0x8

   - /usr/lib/libobjc.A.dylib
   Functions: 755
   Symbols:   119
-  CStrings:  1257
+  CStrings:  1258
 
Functions:
~ sub_100003030 : 1192 -> 1320
CStrings:
+ "RestrictedPerfModeEntryDelay"
```
