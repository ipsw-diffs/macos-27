## libboringssl.dylib

> `/usr/lib/libboringssl.dylib`

```diff

-583.80.6.0.0
-  __TEXT.__text: 0xa4670
+583.80.7.0.0
+  __TEXT.__text: 0xa47f8
   __TEXT.__objc_methlist: 0x1dc
   __TEXT.__cstring: 0x1382c
   __TEXT.__const: 0xff58
   __TEXT.__oslogstring: 0x6ae6
   __TEXT.__gcc_except_tab: 0x289c
-  __TEXT.__unwind_info: 0x3530
+  __TEXT.__unwind_info: 0x3538
   __TEXT.__eh_frame: 0x190
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 3277
+  Functions: 3278
   Symbols:   3829
   CStrings:  3481
 
Functions:
~ _boringssl_helper_copy_certificates_from_CRYPTO_BUFFERs : 944 -> 1132
~ _boringssl_helper_copy_certificates_from_CRYPTO_BUFFERs.cold.1 : 164 -> 204
+ _boringssl_helper_copy_public_key_from_certificates.cold.1
```
