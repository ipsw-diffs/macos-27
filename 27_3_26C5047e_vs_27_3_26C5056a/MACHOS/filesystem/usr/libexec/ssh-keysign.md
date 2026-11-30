## ssh-keysign

> `/usr/libexec/ssh-keysign`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__got`
- `__DATA.__data`

```diff

-369.60.3.0.0
-  __TEXT.__text: 0x34740
-  __TEXT.__auth_stubs: 0xd60
-  __TEXT.__const: 0x1c0c8
-  __TEXT.__cstring: 0x5285
-  __TEXT.__unwind_info: 0x6f0
-  __TEXT.__eh_frame: 0x50
-  __DATA_CONST.__const: 0x1e90
-  __DATA_CONST.__auth_got: 0x6b0
+369.61.1.0.0
+  __TEXT.__text: 0x35b08
+  __TEXT.__auth_stubs: 0xd90
+  __TEXT.__const: 0x8f48
+  __TEXT.__cstring: 0x52c9
+  __TEXT.__unwind_info: 0x710
+  __TEXT.__eh_frame: 0x110
+  __DATA_CONST.__const: 0x1f00
+  __DATA_CONST.__auth_got: 0x6c8
   __DATA_CONST.__got: 0x38
-  __DATA_CONST.__auth_ptr: 0x38
+  __DATA_CONST.__auth_ptr: 0x30
   __DATA.__data: 0xe0
   __DATA.__bss: 0x338
   __DATA.__common: 0x18

   - /usr/lib/libpam.2.dylib
   - /usr/lib/libresolv.9.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 405
-  Symbols:   244
-  CStrings:  850
+  Functions: 409
+  Symbols:   247
+  CStrings:  852
 
Symbols:
+ _SHA512_Final
+ _SHA512_Init
+ _SHA512_Update
CStrings:
+ "'`\";&<>|(){}$\\"
+ "OpenSSH_10.6p1"
+ "crypto_sign_ed25519_verify_detached failed: %d"
+ "key algorithm not supported"
+ "ssh-ed25519-cert-v01@openssh.com,ecdsa-sha2-nistp256-cert-v01@openssh.com,ecdsa-sha2-nistp384-cert-v01@openssh.com,ecdsa-sha2-nistp521-cert-v01@openssh.com,sk-ssh-ed25519-cert-v01@openssh.com,sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,webauthn-sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256-cert-v01@openssh.com,ssh-mldsa44-ed25519-cert,ssh-ed25519,ecdsa-sha2-nistp256,ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,sk-ssh-ed25519@openssh.com,sk-ecdsa-sha2-nistp256@openssh.com,webauthn-sk-ecdsa-sha2-nistp256@openssh.com,rsa-sha2-512,rsa-sha2-256,ssh-mldsa44-ed25519"
+ "ssh-mldsa44-ed25519"
+ "ssh-mldsa44-ed25519-cert"
+ "transport"
- "'`\";&<>|(){}"
- "OpenSSH_10.5p1"
- "crypto_sign_ed25519_open failed: %d"
- "ssh-ed25519-cert-v01@openssh.com,ecdsa-sha2-nistp256-cert-v01@openssh.com,ecdsa-sha2-nistp384-cert-v01@openssh.com,ecdsa-sha2-nistp521-cert-v01@openssh.com,sk-ssh-ed25519-cert-v01@openssh.com,sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,webauthn-sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256-cert-v01@openssh.com,ssh-ed25519,ecdsa-sha2-nistp256,ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,sk-ssh-ed25519@openssh.com,sk-ecdsa-sha2-nistp256@openssh.com,webauthn-sk-ecdsa-sha2-nistp256@openssh.com,rsa-sha2-512,rsa-sha2-256"
- "ssh-mldsa44-ed25519-cert-v01@openssh.com"
- "ssh-mldsa44-ed25519@openssh.com"
```
