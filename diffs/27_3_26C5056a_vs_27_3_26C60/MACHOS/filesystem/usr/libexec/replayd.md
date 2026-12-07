## replayd

> `/usr/libexec/replayd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__cstring`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__got`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 770.4.1.0.0
-  __TEXT.__text: 0xcb138
+  __TEXT.__text: 0xcb1e4
   __TEXT.__auth_stubs: 0x1d10
-  __TEXT.__objc_stubs: 0xf2e0
+  __TEXT.__objc_stubs: 0xf300
   __TEXT.__objc_methlist: 0x78cc
   __TEXT.__const: 0x430
   __TEXT.__oslogstring: 0x164ca
Functions:
~ sub_1000228c8 : 716 -> 836
~ sub_100090e38 -> sub_100090eb0 : 760 -> 812
```
