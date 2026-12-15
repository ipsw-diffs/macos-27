## tmutil

> `/usr/bin/tmutil`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__cstring`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_typeref`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_entry`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-2616.3.1.0.0
-  __TEXT.__text: 0x23dcc
-  __TEXT.__auth_stubs: 0x1070
+2616.3.3.0.0
+  __TEXT.__text: 0x23f1c
+  __TEXT.__auth_stubs: 0x10d0
   __TEXT.__objc_stubs: 0x3540
   __TEXT.__objc_methlist: 0xc64
   __TEXT.__const: 0x6a0

   __TEXT.__objc_methname: 0x34da
   __TEXT.__objc_classname: 0x21b
   __TEXT.__objc_methtype: 0x49d
-  __TEXT.__gcc_except_tab: 0x360
+  __TEXT.__gcc_except_tab: 0x370
   __TEXT.__constg_swiftt: 0x270
   __TEXT.__swift5_typeref: 0x3bf
   __TEXT.__swift5_builtin: 0x78

   __TEXT.__swift_as_cont: 0x58
   __TEXT.__swift5_entry: 0x8
   __TEXT.__swift5_mpenum: 0x8
-  __TEXT.__unwind_info: 0x958
+  __TEXT.__unwind_info: 0x968
   __TEXT.__eh_frame: 0xc30
-  __DATA_CONST.__const: 0x17a1
+  __DATA_CONST.__const: 0x1801
   __DATA_CONST.__cfstring: 0x1040
   __DATA_CONST.__objc_classlist: 0x70
   __DATA_CONST.__objc_catlist: 0x30

   __DATA_CONST.__objc_arraydata: 0x18
   __DATA_CONST.__objc_arrayobj: 0x18
   __DATA_CONST.__objc_intobj: 0x18
-  __DATA_CONST.__auth_got: 0x848
+  __DATA_CONST.__auth_got: 0x878
   __DATA_CONST.__got: 0x4c0
   __DATA_CONST.__auth_ptr: 0x1b0
   __DATA.__objc_const: 0x16f0

   - /usr/lib/swift/libswift_DarwinFoundation2.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 620
-  Symbols:   499
+  Functions: 623
+  Symbols:   505
   CStrings:  1136
 
Symbols:
+ _dispatch_group_create
+ _dispatch_group_enter
+ _dispatch_group_leave
+ _dispatch_group_notify
+ _objc_sync_enter
+ _objc_sync_exit
CStrings:
+ "Dec  4 2026"
- "Nov 14 2026"
```
