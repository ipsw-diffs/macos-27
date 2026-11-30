## ssh-keyscan

> `/usr/bin/ssh-keyscan`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__const`
- `__DATA_CONST.__got`

```diff

-369.60.3.0.0
-  __TEXT.__text: 0x38874
-  __TEXT.__auth_stubs: 0xca0
-  __TEXT.__const: 0x1b260
-  __TEXT.__cstring: 0x4f80
-  __TEXT.__unwind_info: 0x810
-  __TEXT.__eh_frame: 0xa0
+369.61.1.0.0
+  __TEXT.__text: 0x39e0c
+  __TEXT.__auth_stubs: 0xcd0
+  __TEXT.__const: 0x80f0
+  __TEXT.__cstring: 0x502a
+  __TEXT.__unwind_info: 0x838
+  __TEXT.__eh_frame: 0x160
   __DATA_CONST.__const: 0x1070
-  __DATA_CONST.__auth_got: 0x650
+  __DATA_CONST.__auth_got: 0x668
   __DATA_CONST.__got: 0x50
-  __DATA_CONST.__auth_ptr: 0x28
+  __DATA_CONST.__auth_ptr: 0x20
   __DATA.__data: 0x20
   __DATA.__common: 0x44
-  __DATA.__bss: 0x269
+  __DATA.__bss: 0x271
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/Kerberos.framework/Versions/A/Kerberos
   - /System/Library/Frameworks/OpenDirectory.framework/Versions/A/OpenDirectory

   - /usr/lib/libpam.2.dylib
   - /usr/lib/libresolv.9.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 499
-  Symbols:   223
-  CStrings:  555
+  Functions: 505
+  Symbols:   226
+  CStrings:  560
 
Symbols:
+ _SHA512_Final
+ _SHA512_Init
+ _SHA512_Update
+ _deflateInit2_
- _deflateInit_
CStrings:
+ " from "
+ "Enabling compression."
+ "WARNING: %sconnection%s%s is not using a post-quantum key exchange algorithm: \"%s\""
+ "crypto_sign_ed25519_verify_detached failed: %d"
+ "kex_check_warn_weak_crypto"
+ "key algorithm not supported"
+ "rekeyed "
+ "ssh-ed25519-cert-v01@openssh.com,ecdsa-sha2-nistp256-cert-v01@openssh.com,ecdsa-sha2-nistp384-cert-v01@openssh.com,ecdsa-sha2-nistp521-cert-v01@openssh.com,sk-ssh-ed25519-cert-v01@openssh.com,sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,webauthn-sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256-cert-v01@openssh.com,ssh-mldsa44-ed25519-cert,ssh-ed25519,ecdsa-sha2-nistp256,ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,sk-ssh-ed25519@openssh.com,sk-ecdsa-sha2-nistp256@openssh.com,webauthn-sk-ecdsa-sha2-nistp256@openssh.com,rsa-sha2-512,rsa-sha2-256,ssh-mldsa44-ed25519"
+ "ssh-mldsa44-ed25519"
+ "ssh-mldsa44-ed25519-cert"
- "Enabling compression at level %d."
- "crypto_sign_ed25519_open failed: %d"
- "ssh-ed25519-cert-v01@openssh.com,ecdsa-sha2-nistp256-cert-v01@openssh.com,ecdsa-sha2-nistp384-cert-v01@openssh.com,ecdsa-sha2-nistp521-cert-v01@openssh.com,sk-ssh-ed25519-cert-v01@openssh.com,sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,webauthn-sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256-cert-v01@openssh.com,ssh-ed25519,ecdsa-sha2-nistp256,ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,sk-ssh-ed25519@openssh.com,sk-ecdsa-sha2-nistp256@openssh.com,webauthn-sk-ecdsa-sha2-nistp256@openssh.com,rsa-sha2-512,rsa-sha2-256"
- "ssh-mldsa44-ed25519-cert-v01@openssh.com"
- "ssh-mldsa44-ed25519@openssh.com"
```
