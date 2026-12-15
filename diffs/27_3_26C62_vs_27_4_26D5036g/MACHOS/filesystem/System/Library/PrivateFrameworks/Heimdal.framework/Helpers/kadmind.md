## kadmind

> `/System/Library/PrivateFrameworks/Heimdal.framework/Helpers/kadmind`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__got`
- `__DATA.__data`

```diff

-725.60.2.0.0
-  __TEXT.__text: 0x39bdc
-  __TEXT.__auth_stubs: 0x14a0
+725.80.8.0.0
+  __TEXT.__text: 0x3a170
+  __TEXT.__auth_stubs: 0x14b0
   __TEXT.__const: 0xaa
   __TEXT.__cstring: 0x2c06
-  __TEXT.__unwind_info: 0x778
+  __TEXT.__unwind_info: 0x780
   __DATA_CONST.__const: 0x2f8
   __DATA_CONST.__cfstring: 0x300
-  __DATA_CONST.__auth_got: 0xa50
+  __DATA_CONST.__auth_got: 0xa58
   __DATA_CONST.__got: 0x80
   __DATA.__data: 0x6d0
   __DATA.__common: 0x20

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libedit.3.dylib
   - /usr/lib/libheimdal-asn1.dylib
-  Functions: 462
-  Symbols:   985
+  Functions: 464
+  Symbols:   988
   CStrings:  509
 
Symbols:
+ _check_delegation_target
+ _check_tl_data
+ _krb5_parse_name_flags
```
