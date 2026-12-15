## tipsd

> `/usr/libexec/tipsd`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_entry`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-866.3.3.0.0
-  __TEXT.__text: 0x17dc8
+866.4.2.0.0
+  __TEXT.__text: 0x17e0c
   __TEXT.__auth_stubs: 0xae0
-  __TEXT.__objc_stubs: 0x2d00
-  __TEXT.__objc_methlist: 0xd18
+  __TEXT.__objc_stubs: 0x2d20
+  __TEXT.__objc_methlist: 0xd28
   __TEXT.__const: 0x376
   __TEXT.__gcc_except_tab: 0x498
   __TEXT.__cstring: 0xccc
-  __TEXT.__objc_methname: 0x368c
+  __TEXT.__objc_methname: 0x36c0
   __TEXT.__oslogstring: 0x1791
   __TEXT.__objc_classname: 0x225
   __TEXT.__objc_methtype: 0x1139

   __TEXT.__swift_as_entry: 0x38
   __TEXT.__swift_as_ret: 0x3c
   __TEXT.__swift_as_cont: 0xac
-  __TEXT.__unwind_info: 0x858
+  __TEXT.__unwind_info: 0x860
   __TEXT.__eh_frame: 0xa20
-  __DATA_CONST.__const: 0xd50
+  __DATA_CONST.__const: 0xd20
   __DATA_CONST.__cfstring: 0x820
   __DATA_CONST.__objc_classlist: 0x18
   __DATA_CONST.__objc_protolist: 0x98

   __DATA_CONST.__got: 0x390
   __DATA_CONST.__auth_ptr: 0xd8
   __DATA.__objc_const: 0xc50
-  __DATA.__objc_selrefs: 0xe68
+  __DATA.__objc_selrefs: 0xe70
   __DATA.__objc_ivar: 0x68
   __DATA.__objc_data: 0xf0
   __DATA.__data: 0x650

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 505
+  Functions: 506
   Symbols:   348
-  CStrings:  896
+  CStrings:  897
 
CStrings:
+ "handleNotifydMatchingEventWithName:multiuserModeOn:"
```
