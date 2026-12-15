## GSS

> `/System/Library/Frameworks/GSS.framework/Versions/A/GSS`

```diff

-725.60.2.0.0
-  __TEXT.__text: 0x4a974
-  __TEXT.__const: 0x494
+725.80.8.0.0
+  __TEXT.__text: 0x4af58
+  __TEXT.__const: 0x49d
   __TEXT.__cstring: 0x3da0
   __TEXT.__oslogstring: 0xb
-  __TEXT.__unwind_info: 0xbf8
+  __TEXT.__unwind_info: 0xc00
   __TEXT.__auth_stubs: 0x0
   __DATA_CONST.__const: 0x1390
   __DATA_CONST.__got: 0x0

   __AUTH_CONST.__cfstring: 0x8e0
   __AUTH_CONST.__auth_got: 0x1030
   __AUTH.__data: 0x288
+  __AUTH.__thread_vars: 0x18
+  __AUTH.__thread_bss: 0x4
   __DATA.__data: 0x160
   __DATA.__bss: 0x29c
   __DATA.__common: 0x8c

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libheimdal-asn1.dylib
   - /usr/lib/libresolv.9.dylib
-  Functions: 747
-  Symbols:   1709
+  Functions: 749
+  Symbols:   1714
   CStrings:  619
 
Symbols:
+ __tlv_bootstrap
+ _parse_token_header
+ _spnego_accept_depth
+ _spnego_accept_depth$tlv$init
+ _verify_mech_token
```
