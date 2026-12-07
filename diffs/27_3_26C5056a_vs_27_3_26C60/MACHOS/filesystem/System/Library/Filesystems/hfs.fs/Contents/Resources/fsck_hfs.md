## fsck_hfs

> `/System/Library/Filesystems/hfs.fs/Contents/Resources/fsck_hfs`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

 753.60.5.0.0
-  __TEXT.__text: 0x34ac4
+  __TEXT.__text: 0x34af8
   __TEXT.__auth_stubs: 0x7c0
   __TEXT.__const: 0x10b4
-  __TEXT.__cstring: 0x703c
+  __TEXT.__cstring: 0x7089
   __TEXT.__unwind_info: 0x690
   __DATA_CONST.__const: 0x378
   __DATA_CONST.__cfstring: 0x40

   - /usr/lib/libSystem.B.dylib
   Functions: 487
   Symbols:   139
-  CStrings:  796
+  CStrings:  797
 
Functions:
~ sub_10000d944 : 1124 -> 1176
CStrings:
+ "\tfirst link EA attrData has an invalid attribute size of %u for dirinode=%u\n"
```
