## secd

> `/usr/libexec/secd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_typeref`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-62460.61.3.0.0
-  __TEXT.__text: 0x28c7a4
+62460.80.43.0.0
+  __TEXT.__text: 0x28c7c8
   __TEXT.__auth_stubs: 0x4160
   __TEXT.__objc_stubs: 0x1ddc0
   __TEXT.__objc_methlist: 0x16050

   __TEXT.__swift5_builtin: 0x14
   __TEXT.__swift5_proto: 0x24
   __TEXT.__swift5_types: 0x20
-  __TEXT.__cstring: 0x2244c
+  __TEXT.__cstring: 0x2244e
   __TEXT.__oslogstring: 0x30004
   __TEXT.__swift5_capture: 0x1bc
   __TEXT.__swift_as_entry: 0x40
Functions:
~ sub_10005a0b0 : 10324 -> 10276
~ sub_100203708 -> sub_1002036d8 : 696 -> 824
~ sub_100250648 -> sub_100250698 : 240 -> 196
CStrings:
+ "client lacks entitlement %@"
- "object for key %s is NULL"
```
