## launchd

> `/sbin/launchd`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_typeref`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_capture`
- `__TEXT.__dof_launchd`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__objc_classlist`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__os_assumes_log`

```diff

-3298.60.20.0.0
-  __TEXT.__text: 0x5c454
+3298.80.15.0.0
+  __TEXT.__text: 0x5c994
   __TEXT.__auth_stubs: 0x23e0
   __TEXT.__init_offsets: 0x4
   __TEXT.__objc_methlist: 0x20c

   __TEXT.__swift5_fieldmd: 0x60
   __TEXT.__swift5_proto: 0x8
   __TEXT.__swift5_types: 0xc
-  __TEXT.__cstring: 0x173aa
+  __TEXT.__cstring: 0x17463
   __TEXT.__swift5_capture: 0x14
   __TEXT.__objc_methtype: 0xf
   __TEXT.__objc_classname: 0x212

   __TEXT.__oslogstring: 0xd5
   __TEXT.__config: 0x3af5
   __TEXT.__dof_launchd: 0x81d
-  __TEXT.__unwind_info: 0x1790
+  __TEXT.__unwind_info: 0x17b0
   __TEXT.__eh_frame: 0x210
-  __DATA_CONST.__const: 0x59f8
+  __DATA_CONST.__const: 0x5a08
   __DATA_CONST.__objc_classlist: 0xc0
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_superrefs: 0xb0

   __DATA.__objc_const: 0xdf0
   __DATA.__objc_selrefs: 0x8
   __DATA.__objc_data: 0x6e0
-  __DATA.__data: 0xae0
+  __DATA.__data: 0xaf0
   __DATA.__os_assumes_log: 0x8
   __DATA.__crash_info: 0x148
   __DATA.__bss: 0xda8

   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_DarwinFoundation1.dylib
-  Functions: 1490
+  Functions: 1496
   Symbols:   661
-  CStrings:  2896
+  CStrings:  2902
 
CStrings:
+ "59GAB85EFG"
+ "@(#)VERSION:Darwin Bootstrapper Version 7.0.0: Fri Dec  4 19:37:47 PST 2026; root:libxpc_executables-3298.80.15~13/launchd/RELEASE_ARM64E"
+ "Darwin Bootstrapper Version 7.0.0: Fri Dec  4 19:37:47 PST 2026; root:libxpc_executables-3298.80.15~13/launchd/RELEASE_ARM64E"
+ "Unexpected domain type: %s"
+ "coalition-history"
+ "coalition-info"
+ "com.apple.private.xpc.launchd.allowed-coalition-history"
+ "com.apple.private.xpc.launchd.allowed-coalition-info"
+ "get loginwindow context"
- "@(#)VERSION:Darwin Bootstrapper Version 7.0.0: Sat Nov 14 19:01:33 PST 2026; root:libxpc_executables-3298.60.20~71/launchd/RELEASE_ARM64E"
- "Darwin Bootstrapper Version 7.0.0: Sat Nov 14 19:01:33 PST 2026; root:libxpc_executables-3298.60.20~71/launchd/RELEASE_ARM64E"
- "Unexpected domain type"
```
