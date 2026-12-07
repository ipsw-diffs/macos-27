## revisiond

> `/System/Library/PrivateFrameworks/GenerationalStorage.framework/Versions/A/Support/revisiond`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`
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

 413.60.8.0.0
-  __TEXT.__text: 0x33270
+  __TEXT.__text: 0x334ac
   __TEXT.__auth_stubs: 0xfe0
-  __TEXT.__objc_stubs: 0x3b60
-  __TEXT.__objc_methlist: 0x15bc
+  __TEXT.__objc_stubs: 0x3b80
+  __TEXT.__objc_methlist: 0x15cc
   __TEXT.__const: 0x278
   __TEXT.__gcc_except_tab: 0x66c
   __TEXT.__cstring: 0x6580
-  __TEXT.__objc_methname: 0x417f
-  __TEXT.__oslogstring: 0x37ac
+  __TEXT.__objc_methname: 0x41a1
+  __TEXT.__oslogstring: 0x380e
   __TEXT.__objc_classname: 0x1b7
   __TEXT.__objc_methtype: 0x15c6
-  __TEXT.__unwind_info: 0x1020
+  __TEXT.__unwind_info: 0x1028
   __DATA_CONST.__const: 0x1360
   __DATA_CONST.__cfstring: 0x3160
   __DATA_CONST.__objc_classlist: 0x88

   __DATA_CONST.__auth_got: 0x800
   __DATA_CONST.__got: 0x2c0
   __DATA.__objc_const: 0x32d0
-  __DATA.__objc_selrefs: 0x11e8
+  __DATA.__objc_selrefs: 0x11f0
   __DATA.__objc_ivar: 0x1f8
   __DATA.__objc_data: 0x550
   __DATA.__data: 0x498

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libprequelite.dylib
   - /usr/lib/libsqlite3.dylib
-  Functions: 1032
+  Functions: 1033
   Symbols:   353
-  CStrings:  1838
+  CStrings:  1840
 
Functions:
~ sub_100015a70 : 800 -> 1100
+ sub_100027138
CStrings:
+ "17:59:56"
+ "Nov 14 2026"
+ "[ERROR] refusing type5 read for fsid %llu fileid %llu: %s is not under a managed generation tree\n"
+ "isPathUnderManagedGenerationTree:"
- "20:11:53"
- "Nov 17 2026"
```
