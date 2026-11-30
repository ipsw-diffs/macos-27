## sshd

> `/usr/sbin/sshd`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__got`
- `__DATA.__data`

```diff

-369.60.3.0.0
-  __TEXT.__text: 0x39c14
-  __TEXT.__auth_stubs: 0xf20
-  __TEXT.__const: 0x1c0c8
-  __TEXT.__cstring: 0x6448
-  __TEXT.__unwind_info: 0x7f8
-  __TEXT.__eh_frame: 0x50
-  __DATA_CONST.__const: 0x1c18
-  __DATA_CONST.__auth_got: 0x790
+369.61.1.0.0
+  __TEXT.__text: 0x3b414
+  __TEXT.__auth_stubs: 0xf50
+  __TEXT.__const: 0x8f48
+  __TEXT.__cstring: 0x65a3
+  __TEXT.__unwind_info: 0x818
+  __TEXT.__eh_frame: 0x110
+  __DATA_CONST.__const: 0x1cf8
+  __DATA_CONST.__auth_got: 0x7a8
   __DATA_CONST.__got: 0x50
-  __DATA_CONST.__auth_ptr: 0x38
+  __DATA_CONST.__auth_ptr: 0x30
   __DATA.__data: 0x260
-  __DATA.__bss: 0x3d8
-  __DATA.__common: 0x7e8
+  __DATA.__bss: 0x7e0
+  __DATA.__common: 0x800
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/Kerberos.framework/Versions/A/Kerberos
   - /System/Library/Frameworks/OpenDirectory.framework/Versions/A/OpenDirectory

   - /usr/lib/libpam.2.dylib
   - /usr/lib/libresolv.9.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 471
-  Symbols:   275
-  CStrings:  993
+  Functions: 475
+  Symbols:   278
+  CStrings:  1010
 
Symbols:
+ _SHA512_Final
+ _SHA512_Init
+ _SHA512_Update
CStrings:
+ " max-pk-ok:%d"
+ "%s line %d: bad %s max-pk-ok value: %s"
+ "%s line %d: invalid path."
+ "%s line %d: invalid shared path."
+ "%s line %d: invalid user path."
+ "%s line %d: missing path."
+ "AgentSocketPath"
+ "OpenSSH_10.6"
+ "OpenSSH_10.6p1"
+ "RESTART FAILED: execpath='%.100s', error: %.100s."
+ "WarnWeakCrypto"
+ "crypto_sign_ed25519_verify_detached failed: %d"
+ "execution path is too long\n"
+ "false"
+ "key algorithm not supported"
+ "max-pk-ok:"
+ "no-pq-kex"
+ "shared:"
+ "ssh-ed25519-cert-v01@openssh.com,ecdsa-sha2-nistp256-cert-v01@openssh.com,ecdsa-sha2-nistp384-cert-v01@openssh.com,ecdsa-sha2-nistp521-cert-v01@openssh.com,sk-ssh-ed25519-cert-v01@openssh.com,sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,webauthn-sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256-cert-v01@openssh.com,ssh-mldsa44-ed25519-cert,ssh-ed25519,ecdsa-sha2-nistp256,ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,sk-ssh-ed25519@openssh.com,sk-ecdsa-sha2-nistp256@openssh.com,webauthn-sk-ecdsa-sha2-nistp256@openssh.com,rsa-sha2-512,rsa-sha2-256,ssh-mldsa44-ed25519"
+ "ssh-mldsa44-ed25519"
+ "ssh-mldsa44-ed25519-cert"
+ "transport"
+ "true"
+ "user:"
+ "user:.ssh/agent"
- "Maxstartups"
- "OpenSSH_10.5"
- "OpenSSH_10.5p1"
- "RESTART FAILED: av[0]='%.100s', error: %.100s."
- "crypto_sign_ed25519_open failed: %d"
- "ssh-ed25519-cert-v01@openssh.com,ecdsa-sha2-nistp256-cert-v01@openssh.com,ecdsa-sha2-nistp384-cert-v01@openssh.com,ecdsa-sha2-nistp521-cert-v01@openssh.com,sk-ssh-ed25519-cert-v01@openssh.com,sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,webauthn-sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256-cert-v01@openssh.com,ssh-ed25519,ecdsa-sha2-nistp256,ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,sk-ssh-ed25519@openssh.com,sk-ecdsa-sha2-nistp256@openssh.com,webauthn-sk-ecdsa-sha2-nistp256@openssh.com,rsa-sha2-512,rsa-sha2-256"
- "ssh-mldsa44-ed25519-cert-v01@openssh.com"
- "ssh-mldsa44-ed25519@openssh.com"
```
