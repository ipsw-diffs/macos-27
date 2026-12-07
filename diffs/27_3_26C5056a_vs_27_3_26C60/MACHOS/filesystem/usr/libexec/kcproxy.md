## kcproxy

> `/usr/libexec/kcproxy`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__got`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 55349.60.2.0.0
-  __TEXT.__text: 0x2674
-  __TEXT.__auth_stubs: 0x570
+  __TEXT.__text: 0x26a4
+  __TEXT.__auth_stubs: 0x580
   __TEXT.__objc_stubs: 0x600
   __TEXT.__objc_methlist: 0x38c
   __TEXT.__const: 0x70

   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x8
-  __DATA_CONST.__auth_got: 0x2c0
+  __DATA_CONST.__auth_got: 0x2c8
   __DATA_CONST.__got: 0xc8
   __DATA.__objc_const: 0x390
   __DATA.__objc_selrefs: 0x2d8

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   Functions: 45
-  Symbols:   119
+  Symbols:   120
   CStrings:  183
 
Symbols:
+ _AuthorizationFree
Functions:
~ sub_100001070 : 156 -> 172
~ sub_100001178 -> sub_100001188 : 152 -> 160
~ sub_1000013b8 -> sub_1000013d0 : 280 -> 304
```
