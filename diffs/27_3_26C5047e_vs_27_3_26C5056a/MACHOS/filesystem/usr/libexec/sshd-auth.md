## sshd-auth

> `/usr/libexec/sshd-auth`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__const`
- `__DATA_CONST.__got`
- `__DATA.__data`

```diff

-369.60.3.0.0
-  __TEXT.__text: 0x4b1e0
-  __TEXT.__auth_stubs: 0x1090
-  __TEXT.__const: 0x1b298
-  __TEXT.__cstring: 0xa4c7
-  __TEXT.__unwind_info: 0xbc0
-  __TEXT.__eh_frame: 0xa0
+369.61.1.0.0
+  __TEXT.__text: 0x4cc34
+  __TEXT.__auth_stubs: 0x10c0
+  __TEXT.__const: 0x8118
+  __TEXT.__cstring: 0xa720
+  __TEXT.__unwind_info: 0xc00
+  __TEXT.__eh_frame: 0x160
   __DATA_CONST.__const: 0x12c0
-  __DATA_CONST.__auth_got: 0x848
+  __DATA_CONST.__auth_got: 0x860
   __DATA_CONST.__got: 0x48
-  __DATA_CONST.__auth_ptr: 0x40
+  __DATA_CONST.__auth_ptr: 0x38
   __DATA.__data: 0x2a0
-  __DATA.__common: 0x828
-  __DATA.__bss: 0x338
+  __DATA.__common: 0x840
+  __DATA.__bss: 0x398
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/Kerberos.framework/Versions/A/Kerberos
   - /System/Library/Frameworks/OpenDirectory.framework/Versions/A/OpenDirectory

   - /usr/lib/libpam.2.dylib
   - /usr/lib/libresolv.9.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 721
-  Symbols:   285
-  CStrings:  1344
+  Functions: 733
+  Symbols:   288
+  CStrings:  1358
 
Symbols:
+ _SHA512_Final
+ _SHA512_Init
+ _SHA512_Update
+ _deflateInit2_
- _deflateInit_
CStrings:
+ " from "
+ ": treating as authentication failure"
+ "Enabling compression."
+ "OpenSSH_10.6"
+ "WARNING: %sconnection%s%s is not using a post-quantum key exchange algorithm: \"%s\""
+ "agent_socket_path"
+ "certificate signature algorithm not in CASignatureAlgorithm"
+ "certificate signature algorithm not in CASignatureAlgorithms"
+ "channel %d: context missing"
+ "channel %d: new %s [%s] (inactive timeout: %f)"
+ "channel type \"%s\" timeout %f seconds"
+ "check_hostbound_hostkey"
+ "crypto_sign_ed25519_verify_detached failed: %d"
+ "deserialise_pubkey_auth_options"
+ "global channel timeout %f seconds"
+ "kex_check_warn_weak_crypto"
+ "key algorithm differs from signature algorithm %s and is not in HostbasedAcceptedAlgorithms"
+ "key algorithm differs from signature algorithm %s and is not in PubkeyAcceptedAlgorithms"
+ "key algorithm not supported"
+ "packet contained wrong host key"
+ "parse hostkey"
+ "pubkey test %d of %d%s"
+ "rekeyed "
+ "serialise hostkey"
+ "set_keepalive"
+ "setsockopt SO_KEEPALIVE fd %d: %s"
+ "ssh-ed25519-cert-v01@openssh.com,ecdsa-sha2-nistp256-cert-v01@openssh.com,ecdsa-sha2-nistp384-cert-v01@openssh.com,ecdsa-sha2-nistp521-cert-v01@openssh.com,sk-ssh-ed25519-cert-v01@openssh.com,sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,webauthn-sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256-cert-v01@openssh.com,ssh-mldsa44-ed25519-cert,ssh-ed25519,ecdsa-sha2-nistp256,ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,sk-ssh-ed25519@openssh.com,sk-ecdsa-sha2-nistp256@openssh.com,webauthn-sk-ecdsa-sha2-nistp256@openssh.com,rsa-sha2-512,rsa-sha2-256,ssh-mldsa44-ed25519"
+ "ssh-mldsa44-ed25519"
+ "ssh-mldsa44-ed25519-cert"
+ "warn_weak_crypto"
- "%s packet contained wrong host key"
- "Enabling compression at level %d."
- "OpenSSH_10.5"
- "cannot decode key: %s"
- "certificate signature algorithm %s"
- "channel %d: new %s [%s] (inactive timeout: %u)"
- "channel type \"%s\" timeout %d seconds"
- "crypto_sign_ed25519_open failed: %d"
- "global channel timeout %d seconds"
- "key_from_blob"
- "parse %s hostkey"
- "pubkey_auth_options"
- "ssh-ed25519-cert-v01@openssh.com,ecdsa-sha2-nistp256-cert-v01@openssh.com,ecdsa-sha2-nistp384-cert-v01@openssh.com,ecdsa-sha2-nistp521-cert-v01@openssh.com,sk-ssh-ed25519-cert-v01@openssh.com,sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,webauthn-sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256-cert-v01@openssh.com,ssh-ed25519,ecdsa-sha2-nistp256,ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,sk-ssh-ed25519@openssh.com,sk-ecdsa-sha2-nistp256@openssh.com,webauthn-sk-ecdsa-sha2-nistp256@openssh.com,rsa-sha2-512,rsa-sha2-256"
- "ssh-mldsa44-ed25519-cert-v01@openssh.com"
- "ssh-mldsa44-ed25519@openssh.com"
- "sshbuf_from failed"
```
