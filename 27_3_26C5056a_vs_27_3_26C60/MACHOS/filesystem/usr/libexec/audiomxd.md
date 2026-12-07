## audiomxd

> `/usr/libexec/audiomxd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`

```diff

 1638.308.0.0.0
-  __TEXT.__text: 0x12cd4
+  __TEXT.__text: 0x12f80
   __TEXT.__realtime: 0x8e4
   __TEXT.__auth_stubs: 0xb90
   __TEXT.__objc_stubs: 0xe0
   __TEXT.__objc_methlist: 0x14
   __TEXT.__const: 0x200
-  __TEXT.__gcc_except_tab: 0x112c
+  __TEXT.__gcc_except_tab: 0x1134
   __TEXT.__cstring: 0xbbd
-  __TEXT.__oslogstring: 0x32fa
+  __TEXT.__oslogstring: 0x337c
   __TEXT.__objc_classname: 0xb
   __TEXT.__objc_methtype: 0x8
   __TEXT.__objc_methname: 0x4e
-  __TEXT.__unwind_info: 0x6b0
+  __TEXT.__unwind_info: 0x6b8
   __DATA_CONST.__const: 0x648
   __DATA_CONST.__cfstring: 0x40
   __DATA_CONST.__objc_classlist: 0x8

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 233
+  Functions: 235
   Symbols:   238
-  CStrings:  353
+  CStrings:  355
 
CStrings:
+ "%25s:%-5d No built-in token found for actionID %d"
+ "%25s:%-5d Overriding inAudioToken '%s' with built-in token '%s' for actionID %d"
```
