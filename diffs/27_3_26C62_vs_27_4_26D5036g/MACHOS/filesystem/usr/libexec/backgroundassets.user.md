## backgroundassets.user

> `/usr/libexec/backgroundassets.user`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__cstring`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_typeref`
- `__TEXT.__swift5_proto`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-279.60.2.0.0
-  __TEXT.__text: 0x5cefc
+279.80.2.0.0
+  __TEXT.__text: 0x5ce68
   __TEXT.__auth_stubs: 0x1670
   __TEXT.__objc_stubs: 0x7580
   __TEXT.__objc_methlist: 0x34ec
   __TEXT.__const: 0x1ae8
   __TEXT.__objc_classname: 0x84e
   __TEXT.__objc_methtype: 0x1932
-  __TEXT.__oslogstring: 0x6cc4
+  __TEXT.__oslogstring: 0x6d44
   __TEXT.__cstring: 0x4110
   __TEXT.__objc_methname: 0x9ad8
   __TEXT.__gcc_except_tab: 0x14c8

   __TEXT.__swift5_assocty: 0xf0
   __TEXT.__swift5_mpenum: 0x8
   __TEXT.__swift5_capture: 0x100
-  __TEXT.__unwind_info: 0x1a78
+  __TEXT.__unwind_info: 0x1a80
   __TEXT.__eh_frame: 0x530
   __DATA_CONST.__const: 0x1fb8
   __DATA_CONST.__cfstring: 0x2500

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 1992
+  Functions: 1996
   Symbols:   656
-  CStrings:  2582
+  CStrings:  2584
 
Symbols:
+ _ffsctl
- _fsctl
CStrings:
+ "BAMarkFilePurgeableForCaller: failed to open %s: %{darwin.errno}d"
+ "BAMarkFilePurgeableForCaller: refusing %s: %{darwin.errno}d"
+ "BAMarkFilePurgeableForCaller: sandbox_check_by_audit_token denied write access to %s"
- "BACallerHasFileAccessForURL: sandbox_check_by_audit_token denied write access to %s"
```
