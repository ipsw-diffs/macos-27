## audioaccessoryd

> `/System/Library/CoreServices/audioaccessoryd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 42.6.0.0.0
-  __TEXT.__text: 0x23c8f0
+  __TEXT.__text: 0x23cd8c
   __TEXT.__auth_stubs: 0x3760
-  __TEXT.__objc_stubs: 0x1b180
+  __TEXT.__objc_stubs: 0x1b1a0
   __TEXT.__objc_methlist: 0xcebc
   __TEXT.__const: 0x4f20
   __TEXT.__gcc_except_tab: 0x5034
-  __TEXT.__cstring: 0x4cd93
+  __TEXT.__cstring: 0x4cf33
   __TEXT.__objc_classname: 0xf83
   __TEXT.__objc_methname: 0x274c5
   __TEXT.__objc_methtype: 0x3ed9

   __TEXT.__swift_as_cont: 0xe8
   __TEXT.__swift5_protos: 0x14
   __TEXT.__swift5_mpenum: 0x14
-  __TEXT.__unwind_info: 0x89d8
+  __TEXT.__unwind_info: 0x89e8
   __TEXT.__eh_frame: 0x2fb8
   __DATA_CONST.__const: 0xc978
-  __DATA_CONST.__cfstring: 0xb140
+  __DATA_CONST.__cfstring: 0xb1a0
   __DATA_CONST.__objc_classlist: 0x378
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x170

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 10958
+  Functions: 10961
   Symbols:   1529
-  CStrings:  14484
+  CStrings:  14493
 
CStrings:
+ "-Seed-mov"
+ "-[BTServicesDaemon _audioQualityShowBanner:title:deviceAddressString:messageKey:messageArgs:timeoutSeconds:]"
+ "-[BTServicesDaemon _audioQualityShowBanner:title:deviceAddressString:messageKey:messageArgs:timeoutSeconds:]_block_invoke"
+ "AudioQualityMonitor"
+ "Banner-AudioQualityMonitor"
+ "Voice Call"
+ "audioQuality banner click result %d"
+ "audioQuality banner user click"
+ "audioQuality: Type %s, Name %@, Addr %@,  Timeout %.3f"
```
