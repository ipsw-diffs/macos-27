## ssh-apple-pkcs11

> `/usr/libexec/ssh-apple-pkcs11`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__got`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

-369.60.3.0.0
-  __TEXT.__text: 0x853bc
-  __TEXT.__auth_stubs: 0x1850
+369.61.1.0.0
+  __TEXT.__text: 0x86a58
+  __TEXT.__auth_stubs: 0x1880
   __TEXT.__objc_stubs: 0x140
-  __TEXT.__const: 0x1c81c
-  __TEXT.__cstring: 0x16019
+  __TEXT.__const: 0x969c
+  __TEXT.__cstring: 0x1611b
   __TEXT.__objc_methname: 0xcb
-  __TEXT.__unwind_info: 0x1240
-  __TEXT.__eh_frame: 0xa0
-  __DATA_CONST.__const: 0x23c0
+  __TEXT.__unwind_info: 0x1278
+  __TEXT.__eh_frame: 0x160
+  __DATA_CONST.__const: 0x2430
   __DATA_CONST.__cfstring: 0x80
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__auth_got: 0xc30
+  __DATA_CONST.__auth_got: 0xc48
   __DATA_CONST.__got: 0x110
-  __DATA_CONST.__auth_ptr: 0x60
+  __DATA_CONST.__auth_ptr: 0x58
   __DATA.__objc_selrefs: 0x50
   __DATA.__data: 0x218
-  __DATA.__bss: 0x9a2
+  __DATA.__bss: 0x9aa
   __DATA.__common: 0x1588
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libpam.2.dylib
   - /usr/lib/libresolv.9.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 1142
-  Symbols:   448
-  CStrings:  3167
+  Functions: 1150
+  Symbols:   451
+  CStrings:  3176
 
Symbols:
+ _SHA512_Final
+ _SHA512_Init
+ _SHA512_Update
+ _deflateInit2_
- _deflateInit_
CStrings:
+ " from "
+ "'`\";&<>|(){}$\\"
+ "Connection information for %s pid %lld\r\n  versions %s -> %s\r\n%s  duration %s\r\n  kexalgorithm %s\r\n  hostkeyalgorithm %s\r\n  cipher %s\r\n  mac %s\r\n  compression %s\r\n  rekey %s %s\r\n  traffic %s in, %s out\r\n%s"
+ "Enabling compression."
+ "OpenSSH_10.6"
+ "OpenSSH_10.6p1"
+ "WARNING: %sconnection%s%s is not using a post-quantum key exchange algorithm: \"%s\""
+ "az"
+ "channel %d: closing after %f seconds of inactivity"
+ "channel %d: context missing"
+ "channel %d: new %s [%s] (inactive timeout: %f)"
+ "channel type \"%s\" timeout %f seconds"
+ "client_channel_request_agent_forwarding"
+ "crh"
+ "crypto_sign_ed25519_verify_detached failed: %d"
+ "global channel timeout %f seconds"
+ "kex_check_warn_weak_crypto"
+ "key algorithm not supported"
+ "labeled channel %d as %s (inactive timeout %f)"
+ "rekeyed "
+ "server replied to PK_OK with signature type %s not in PubkeyAcceptedAlgorithms"
+ "set_keepalive"
+ "setsockopt SO_KEEPALIVE fd %d: %s"
+ "ssh-ed25519-cert-v01@openssh.com,ecdsa-sha2-nistp256-cert-v01@openssh.com,ecdsa-sha2-nistp384-cert-v01@openssh.com,ecdsa-sha2-nistp521-cert-v01@openssh.com,sk-ssh-ed25519-cert-v01@openssh.com,sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,webauthn-sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256-cert-v01@openssh.com,ssh-mldsa44-ed25519-cert,ssh-ed25519,ecdsa-sha2-nistp256,ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,sk-ssh-ed25519@openssh.com,sk-ecdsa-sha2-nistp256@openssh.com,webauthn-sk-ecdsa-sha2-nistp256@openssh.com,rsa-sha2-512,rsa-sha2-256,ssh-mldsa44-ed25519"
+ "ssh-mldsa44-ed25519"
+ "ssh-mldsa44-ed25519-cert"
+ "tr"
+ "transport"
- "'`\";&<>|(){}"
- "Connection information for %s pid %lld\r\n%s  duration %s\r\n  kexalgorithm %s\r\n  hostkeyalgorithm %s\r\n  cipher %s\r\n  mac %s\r\n  compression %s\r\n  rekey %s %s\r\n  traffic %s in, %s out\r\n%s"
- "Enabling compression at level %d."
- "OpenSSH_10.5"
- "OpenSSH_10.5p1"
- "TR"
- "canonicalizePermittedcnames"
- "channel %d: closing after %u seconds of inactivity"
- "channel %d: new %s [%s] (inactive timeout: %u)"
- "channel type \"%s\" timeout %d seconds"
- "client_channel_reqest_agent_forwarding"
- "crypto_sign_ed25519_open failed: %d"
- "global channel timeout %d seconds"
- "input_userauth_pk_ok: no authentication context"
- "labeled channel %d as %s (inactive timeout %u)"
- "setsockopt SO_KEEPALIVE: %.100s"
- "ssh-ed25519-cert-v01@openssh.com,ecdsa-sha2-nistp256-cert-v01@openssh.com,ecdsa-sha2-nistp384-cert-v01@openssh.com,ecdsa-sha2-nistp521-cert-v01@openssh.com,sk-ssh-ed25519-cert-v01@openssh.com,sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,webauthn-sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256-cert-v01@openssh.com,ssh-ed25519,ecdsa-sha2-nistp256,ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,sk-ssh-ed25519@openssh.com,sk-ecdsa-sha2-nistp256@openssh.com,webauthn-sk-ecdsa-sha2-nistp256@openssh.com,rsa-sha2-512,rsa-sha2-256"
- "ssh-mldsa44-ed25519-cert-v01@openssh.com"
- "ssh-mldsa44-ed25519@openssh.com"
```
