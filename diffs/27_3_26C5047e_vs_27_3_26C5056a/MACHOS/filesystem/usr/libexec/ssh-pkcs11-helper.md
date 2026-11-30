## ssh-pkcs11-helper

> `/usr/libexec/ssh-pkcs11-helper`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__const`
- `__DATA_CONST.__got`

```diff

-369.60.3.0.0
-  __TEXT.__text: 0x264d4
-  __TEXT.__auth_stubs: 0xae0
-  __TEXT.__const: 0x1b034
-  __TEXT.__cstring: 0x24ee
-  __TEXT.__unwind_info: 0x4c8
-  __TEXT.__eh_frame: 0x50
+369.61.1.0.0
+  __TEXT.__text: 0x2789c
+  __TEXT.__auth_stubs: 0xb10
+  __TEXT.__const: 0x7eb4
+  __TEXT.__cstring: 0x24f9
+  __TEXT.__unwind_info: 0x4e8
+  __TEXT.__eh_frame: 0x110
   __DATA_CONST.__const: 0x8a8
-  __DATA_CONST.__auth_got: 0x570
+  __DATA_CONST.__auth_got: 0x588
   __DATA_CONST.__got: 0x28
-  __DATA_CONST.__auth_ptr: 0x20
+  __DATA_CONST.__auth_ptr: 0x18
   __DATA.__data: 0x10
   __DATA.__common: 0x38
-  __DATA.__bss: 0x230
+  __DATA.__bss: 0x238
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/Kerberos.framework/Versions/A/Kerberos
   - /System/Library/Frameworks/OpenDirectory.framework/Versions/A/OpenDirectory

   - /usr/lib/libpam.2.dylib
   - /usr/lib/libresolv.9.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 263
-  Symbols:   183
-  CStrings:  357
+  Functions: 267
+  Symbols:   186
+  CStrings:  358
 
Symbols:
+ _SHA512_Final
+ _SHA512_Init
+ _SHA512_Update
CStrings:
+ "crypto_sign_ed25519_verify_detached failed: %d"
+ "key algorithm not supported"
+ "ssh-mldsa44-ed25519"
+ "ssh-mldsa44-ed25519-cert"
- "crypto_sign_ed25519_open failed: %d"
- "ssh-mldsa44-ed25519-cert-v01@openssh.com"
- "ssh-mldsa44-ed25519@openssh.com"
```
