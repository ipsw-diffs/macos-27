## DumpPanicRecoveryOS

> `/usr/libexec/DumpPanicRecoveryOS`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

 41.60.3.0.0
-  __TEXT.__text: 0x294e8
+  __TEXT.__text: 0x294a8
   __TEXT.__auth_stubs: 0xc30
   __TEXT.__objc_stubs: 0x2120
   __TEXT.__objc_methlist: 0x78c
Functions:
~ sub_100017da0 : 68 -> 20
~ sub_10001bdb0 -> sub_10001bd80 : 144 -> 128
```
