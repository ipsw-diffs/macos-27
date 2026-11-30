## ssh-sk-helper

> `/usr/libexec/ssh-sk-helper`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__const`
- `__DATA_CONST.__got`

```diff

-369.60.3.0.0
-  __TEXT.__text: 0x25094
-  __TEXT.__auth_stubs: 0x930
-  __TEXT.__const: 0x1afac
-  __TEXT.__cstring: 0x1d3d
-  __TEXT.__unwind_info: 0x4d0
-  __TEXT.__eh_frame: 0x50
+369.61.1.0.0
+  __TEXT.__text: 0x2645c
+  __TEXT.__auth_stubs: 0x960
+  __TEXT.__const: 0x7e2c
+  __TEXT.__cstring: 0x1d48
+  __TEXT.__unwind_info: 0x4f0
+  __TEXT.__eh_frame: 0x110
   __DATA_CONST.__const: 0xb28
-  __DATA_CONST.__auth_got: 0x498
+  __DATA_CONST.__auth_got: 0x4b0
   __DATA_CONST.__got: 0x30
-  __DATA_CONST.__auth_ptr: 0x18
+  __DATA_CONST.__auth_ptr: 0x10
   __DATA.__data: 0x10
-  __DATA.__bss: 0x228
+  __DATA.__bss: 0x230
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/Kerberos.framework/Versions/A/Kerberos
   - /System/Library/Frameworks/OpenDirectory.framework/Versions/A/OpenDirectory

   - /usr/lib/libpam.2.dylib
   - /usr/lib/libresolv.9.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 268
-  Symbols:   165
-  CStrings:  288
+  Functions: 272
+  Symbols:   168
+  CStrings:  289
 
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
