## asr

> `/usr/sbin/asr`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

-633.60.2.0.0
-  __TEXT.__text: 0x4001c
+633.80.2.0.0
+  __TEXT.__text: 0x40054
   __TEXT.__auth_stubs: 0x2290
   __TEXT.__objc_stubs: 0x640
   __TEXT.__objc_methlist: 0xec
   __TEXT.__const: 0x508
-  __TEXT.__cstring: 0x7703
+  __TEXT.__cstring: 0x7749
   __TEXT.__ustring: 0x3dbe
   __TEXT.__objc_methname: 0x476
   __TEXT.__objc_classname: 0x4c

   - /usr/lib/libz.1.dylib
   Functions: 548
   Symbols:   624
-  CStrings:  1402
+  CStrings:  1404
 
Functions:
~ sub_100025418 : 504 -> 560
CStrings:
+ "Checksum data has invalid size: %ld"
+ "Checksum entry has the wrong type"
```
