## libboringssl.dylib

> `/usr/lib/libboringssl.dylib`

```diff

-583.61.1.0.0
-  __TEXT.__text: 0xa4850
+583.80.6.0.0
+  __TEXT.__text: 0xa4670
   __TEXT.__objc_methlist: 0x1dc
-  __TEXT.__cstring: 0x13864
+  __TEXT.__cstring: 0x1382c
   __TEXT.__const: 0xff58
-  __TEXT.__oslogstring: 0x6acd
-  __TEXT.__gcc_except_tab: 0x28b4
-  __TEXT.__unwind_info: 0x3538
+  __TEXT.__oslogstring: 0x6ae6
+  __TEXT.__gcc_except_tab: 0x289c
+  __TEXT.__unwind_info: 0x3530
   __TEXT.__eh_frame: 0x190
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __DATA_CONST.__objc_classlist: 0x40
   __DATA_CONST.__objc_protolist: 0x48
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xe0
+  __DATA_CONST.__objc_selrefs: 0xe8
   __DATA_CONST.__objc_superrefs: 0x20
   __DATA_CONST.__got: 0x0
-  __AUTH_CONST.__const: 0x2368
+  __AUTH_CONST.__const: 0x2338
   __AUTH_CONST.__cfstring: 0xc0
   __AUTH_CONST.__objc_const: 0x22e8
   __AUTH_CONST.__weak_auth_got: 0x8
-  __AUTH_CONST.__auth_got: 0xe70
+  __AUTH_CONST.__auth_got: 0xe68
   __AUTH.__objc_data: 0x140
   __AUTH.__data: 0x28
   __DATA.__objc_ivar: 0x330

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 3276
-  Symbols:   3830
-  CStrings:  3483
+  Functions: 3277
+  Symbols:   3829
+  CStrings:  3481
 
Symbols:
+ _CRYPTO_BUFFER_alloc
+ _objc_msgSend$UTF8String
+ _objc_msgSend$description
+ _objc_retainAutorelease
+ _uncompress2
- GCC_except_table67
- ___block_descriptor_64_e8_32r_e12_B24?0r*8Q16lu48l8
- ___boringssl_context_zlib_uncompress_data_block_invoke
- _inflate
- _inflateEnd
- _inflateInit_
CStrings:
+ "%{public}s(%d) %{public}s[%p] CRYPTO_BUFFER_alloc failed"
+ "%{public}s(%d) %{public}s[%p] Decompressed %lu of %zu bytes using %lu of %zu input bytes"
+ "%{public}s(%d) %{public}s[%p] Peer name is not valid UTF-8, not building a trust reference"
+ "%{public}s(%d) %{public}s[%p] Returning from internal verify block with result: %{bool}d (error %ld: %{public}s)"
+ "%{public}s(%d) %{public}s[%p] uncompress2 failed: %d"
- "%{public}s(%d) %{public}s[%p] Incorrect uncompressed length. Expected %zu, got %zu"
- "%{public}s(%d) %{public}s[%p] Returning from internal verify block with result: %{bool}d (%{public}@)"
- "%{public}s(%d) %{public}s[%p] Uncompressed data length exceeded buffer bounds"
- "%{public}s(%d) %{public}s[%p] Wrote decompressed certificate data"
- "%{public}s(%d) %{public}s[%p] inflateInit failed"
- "@ `"
- "boringssl_context_zlib_uncompress_data_block_invoke"
```
