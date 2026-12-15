## IOMFBDiagnose

> `/usr/bin/IOMFBDiagnose`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__cfstring`
- `__DATA.__objc_selrefs`

```diff

-700.51.12.7.0
+700.52.2.2.0
   __TEXT.__text: 0x10ab8
   __TEXT.__auth_stubs: 0x2b0
   __TEXT.__objc_stubs: 0xe0
   __TEXT.__const: 0xb74
-  __TEXT.__cstring: 0x8600
+  __TEXT.__cstring: 0x8664
   __TEXT.__objc_methname: 0x62
   __TEXT.__unwind_info: 0x258
-  __DATA_CONST.__const: 0xd90
+  __DATA_CONST.__const: 0xdc0
   __DATA_CONST.__cfstring: 0xbe0
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__auth_got: 0x160

   - /usr/lib/libobjc.A.dylib
   Functions: 123
   Symbols:   56
-  CStrings:  1372
+  CStrings:  1378
 
CStrings:
+ "PBLCursorPIODMA"
+ "PBLCursorSM3Fence"
+ "PBLFastUpdate"
+ "PBLFastUpdateCancel"
+ "PBLFastUpdateDone"
+ "PBLSwapSubmit"
```
