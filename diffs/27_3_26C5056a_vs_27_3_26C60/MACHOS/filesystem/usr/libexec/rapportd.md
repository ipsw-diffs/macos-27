## rapportd

> `/usr/libexec/rapportd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__objc_methname`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_acfuncs`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__auth_got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 751.300.72.0.0
-  __TEXT.__text: 0x18faa0
+  __TEXT.__text: 0x18fb28
   __TEXT.__auth_stubs: 0x35c0
   __TEXT.__objc_stubs: 0x12940
   __TEXT.__objc_methlist: 0x9c88
   __TEXT.__const: 0x67e0
-  __TEXT.__cstring: 0x374d6
+  __TEXT.__cstring: 0x37536
   __TEXT.__objc_classname: 0x105f
   __TEXT.__objc_methtype: 0x49a1
-  __TEXT.__gcc_except_tab: 0x24d0
+  __TEXT.__gcc_except_tab: 0x24d8
   __TEXT.__objc_methname: 0x1bdc7
   __TEXT.__oslogstring: 0x34e2
   __TEXT.__swift5_typeref: 0x1854

   __TEXT.__unwind_info: 0x7098
   __TEXT.__eh_frame: 0x517c
   __DATA_CONST.__const: 0x8670
-  __DATA_CONST.__cfstring: 0x9fe0
+  __DATA_CONST.__cfstring: 0x9fc0
   __DATA_CONST.__objc_classlist: 0x3a0
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x170

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 8306
+  Functions: 8307
   Symbols:   1373
   CStrings:  11020
 
CStrings:
+ "### Multi-user device %@ claims the local account without an Owner proof; dropping the account\n"
+ "-[RPCompanionLinkDaemon registerForDaemonEvents]_block_invoke_5"
+ "resolveIdentityforSignature:data:flags:statedAccountAltDSID:"
+ "verifyIdentityProof:statedAccountAltDSID:"
- "-[RPCompanionLinkDaemon registerForDaemonEvents]_block_invoke_4"
- "_sigPD"
- "resolveIdentityforSignature:data:flags:accountaltDSID:"
- "verifyIdentityProof:accountAltDSID:"
```
