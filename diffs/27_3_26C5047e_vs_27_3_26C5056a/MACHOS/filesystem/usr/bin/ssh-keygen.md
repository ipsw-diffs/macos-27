## ssh-keygen

> `/usr/bin/ssh-keygen`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__const`
- `__DATA_CONST.__got`

```diff

-369.60.3.0.0
-  __TEXT.__text: 0x4306c
-  __TEXT.__auth_stubs: 0x12a0
-  __TEXT.__const: 0x1c0f8
-  __TEXT.__cstring: 0x80af
-  __TEXT.__unwind_info: 0x8e0
-  __TEXT.__eh_frame: 0x50
+369.61.1.0.0
+  __TEXT.__text: 0x44824
+  __TEXT.__auth_stubs: 0x12d0
+  __TEXT.__const: 0x8f88
+  __TEXT.__cstring: 0x8137
+  __TEXT.__unwind_info: 0x918
+  __TEXT.__eh_frame: 0x110
   __DATA_CONST.__const: 0xb98
-  __DATA_CONST.__auth_got: 0x950
+  __DATA_CONST.__auth_got: 0x968
   __DATA_CONST.__got: 0x58
-  __DATA_CONST.__auth_ptr: 0x40
+  __DATA_CONST.__auth_ptr: 0x38
   __DATA.__data: 0x20
   __DATA.__common: 0x30
-  __DATA.__bss: 0xb88
+  __DATA.__bss: 0xb90
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/Kerberos.framework/Versions/A/Kerberos
   - /System/Library/Frameworks/OpenDirectory.framework/Versions/A/OpenDirectory

   - /usr/lib/libpam.2.dylib
   - /usr/lib/libresolv.9.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 531
-  Symbols:   319
-  CStrings:  1210
+  Functions: 537
+  Symbols:   322
+  CStrings:  1222
 
Symbols:
+ _SHA512_Final
+ _SHA512_Init
+ _SHA512_Update
CStrings:
+ "\nPrivate %s key:\n"
+ "   "
+ "%.4zu: "
+ "%02x "
+ "Public %s key:\n"
+ "az"
+ "buffer len = %zu\n"
+ "crh"
+ "crypto_sign_ed25519_verify_detached failed: %d"
+ "do_convert_to_hexdump"
+ "hexdump"
+ "key algorithm not supported"
+ "serialise private"
+ "ssh-mldsa44-ed25519"
+ "ssh-mldsa44-ed25519-cert"
+ "tr"
- "TR"
- "crypto_sign_ed25519_open failed: %d"
- "ssh-mldsa44-ed25519-cert-v01@openssh.com"
- "ssh-mldsa44-ed25519@openssh.com"
```
