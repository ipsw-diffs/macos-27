## cameraispdarwinsimd

> `/usr/libexec/cameraispdarwinsimd`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-20.203.1.0.0
-  __TEXT.__text: 0x15988
+20.306.0.0.0
+  __TEXT.__text: 0x15ac8
   __TEXT.__auth_stubs: 0xdb0
   __TEXT.__init_offsets: 0x4
-  __TEXT.__cstring: 0x1f3d
+  __TEXT.__cstring: 0x1f3b
   __TEXT.__const: 0x170
-  __TEXT.__gcc_except_tab: 0x208
-  __TEXT.__oslogstring: 0x23dc
-  __TEXT.__unwind_info: 0x560
+  __TEXT.__gcc_except_tab: 0x228
+  __TEXT.__oslogstring: 0x23cf
+  __TEXT.__unwind_info: 0x570
   __DATA_CONST.__const: 0x7d88
   __DATA_CONST.__cfstring: 0x5e0
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__auth_got: 0x6e0
   __DATA_CONST.__got: 0xc8
-  __DATA_CONST.__auth_ptr: 0x10
+  __DATA_CONST.__auth_ptr: 0x18
   __DATA.__data: 0x5ace70
   __DATA.__bss: 0x378
   __DATA.__common: 0x8

   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 304
+  Functions: 305
   Symbols:   251
   CStrings:  439
 
CStrings:
+ "%s: CloseInterfaceToSavageCam without a matching open\n"
+ "20.306"
- "20.203.1"
- "ISP still in use by another session; keeping shared interface open\n"
```
