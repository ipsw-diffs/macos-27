## smd

> `/usr/libexec/smd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__cfstring`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

-3298.60.20.0.0
+3298.80.15.0.0
   __TEXT.__text: 0x106c8
   __TEXT.__auth_stubs: 0xc80
   __TEXT.__objc_stubs: 0x1500
   __TEXT.__objc_methlist: 0x9f0
   __TEXT.__const: 0x2a0
-  __TEXT.__cstring: 0x1b66
+  __TEXT.__cstring: 0x1bd3
   __TEXT.__oslogstring: 0x1948
   __TEXT.__objc_classname: 0x1b1
   __TEXT.__objc_methtype: 0xa85
   __TEXT.__objc_methname: 0x14d1
   __TEXT.__gcc_except_tab: 0x2dc
   __TEXT.__unwind_info: 0x4b8
-  __DATA_CONST.__const: 0x6a8
+  __DATA_CONST.__const: 0x6b8
   __DATA_CONST.__cfstring: 0x1c0
   __DATA_CONST.__objc_classlist: 0x70
   __DATA_CONST.__objc_catlist: 0x10

   - /usr/lib/libobjc.A.dylib
   Functions: 284
   Symbols:   246
-  CStrings:  746
+  CStrings:  748
 
CStrings:
+ "@(#)VERSION:Darwin Privileged Tool Bootstrapper Version 2.0.0: Fri Dec  4 19:39:57 PST 2026; root:libxpc_executables-3298.80.15~13/smd/RELEASE_ARM64E"
+ "Darwin Privileged Tool Bootstrapper Version 2.0.0: Fri Dec  4 19:39:57 PST 2026; root:libxpc_executables-3298.80.15~13/smd/RELEASE_ARM64E"
+ "com.apple.private.xpc.launchd.allowed-coalition-history"
+ "com.apple.private.xpc.launchd.allowed-coalition-info"
- "@(#)VERSION:Darwin Privileged Tool Bootstrapper Version 2.0.0: Sat Nov 14 19:03:34 PST 2026; root:libxpc_executables-3298.60.20~71/smd/RELEASE_ARM64E"
- "Darwin Privileged Tool Bootstrapper Version 2.0.0: Sat Nov 14 19:03:34 PST 2026; root:libxpc_executables-3298.60.20~71/smd/RELEASE_ARM64E"
```
