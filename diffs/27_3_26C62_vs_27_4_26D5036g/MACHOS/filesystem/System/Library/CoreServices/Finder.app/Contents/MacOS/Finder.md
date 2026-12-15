## Finder

> `/System/Library/CoreServices/Finder.app/Contents/MacOS/Finder`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-1865.2.8.0.0
-  __TEXT.__text: 0x7edb60
+1865.2.9.0.0
+  __TEXT.__text: 0x7edc8c
   __TEXT.__auth_stubs: 0x72b0
-  __TEXT.__objc_stubs: 0x46a00
+  __TEXT.__objc_stubs: 0x46a20
   __TEXT.__init_offsets: 0x6c4
   __TEXT.__objc_methlist: 0x32084
   __TEXT.__const: 0x68584
-  __TEXT.__gcc_except_tab: 0xccb80
+  __TEXT.__gcc_except_tab: 0xccbb0
   __TEXT.__cstring: 0x1aa3c
-  __TEXT.__objc_methname: 0x5df42
+  __TEXT.__objc_methname: 0x5df52
   __TEXT.__objc_classname: 0x7005
   __TEXT.__objc_methtype: 0x2e76b
   __TEXT.__oslogstring: 0x963

   __DATA_CONST.__got: 0x2dd8
   __DATA_CONST.__auth_ptr: 0xe48
   __DATA.__objc_const: 0x4d0a0
-  __DATA.__objc_selrefs: 0x15d78
+  __DATA.__objc_selrefs: 0x15d80
   __DATA.__objc_ivar: 0x3678
   __DATA.__objc_data: 0x11978
   __DATA.__data: 0x8978

   - /usr/lib/swift/libswiftsimd.dylib
   Functions: 48951
   Symbols:   3735
-  CStrings:  23818
+  CStrings:  23819
 
Functions:
~ sub_100522fb8 : 540 -> 472
~ sub_1005fcba0 -> sub_1005fcb5c : 192 -> 532
~ sub_1005fcc60 -> sub_1005fcd70 : 176 -> 204
CStrings:
+ "saveSearchFromPanel:"
```
