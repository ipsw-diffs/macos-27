## sshd-session

> `/usr/libexec/sshd-session`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__got`
- `__DATA.__data`

```diff

-369.60.3.0.0
-  __TEXT.__text: 0x7f168
-  __TEXT.__auth_stubs: 0x18e0
-  __TEXT.__const: 0x1b350
-  __TEXT.__cstring: 0x15ad9
-  __TEXT.__unwind_info: 0x12d0
-  __TEXT.__eh_frame: 0xa0
-  __DATA_CONST.__const: 0x22e8
-  __DATA_CONST.__auth_got: 0xc70
+369.61.1.0.0
+  __TEXT.__text: 0x81470
+  __TEXT.__auth_stubs: 0x1940
+  __TEXT.__const: 0x81f0
+  __TEXT.__cstring: 0x15f22
+  __TEXT.__unwind_info: 0x1320
+  __TEXT.__eh_frame: 0x160
+  __DATA_CONST.__const: 0x23c8
+  __DATA_CONST.__auth_got: 0xca0
   __DATA_CONST.__got: 0x68
-  __DATA_CONST.__auth_ptr: 0x68
+  __DATA_CONST.__auth_ptr: 0x60
   __DATA.__data: 0x560
-  __DATA.__common: 0x870
-  __DATA.__bss: 0xac8
+  __DATA.__common: 0x888
+  __DATA.__bss: 0xae0
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/Kerberos.framework/Versions/A/Kerberos
   - /System/Library/Frameworks/OpenDirectory.framework/Versions/A/OpenDirectory

   - /usr/lib/libpam.2.dylib
   - /usr/lib/libresolv.9.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 1190
-  Symbols:   432
-  CStrings:  3279
+  Functions: 1204
+  Symbols:   438
+  CStrings:  3323
 
Symbols:
+ _SHA512_Final
+ _SHA512_Init
+ _SHA512_Update
+ _deflateInit2_
+ _mkdirat
+ _mkdtemp
+ _openat
- _deflateInit_
CStrings:
+ " from "
+ "%lld"
+ "%s line %d: bad %s max-pk-ok value: %s"
+ "%s line %d: invalid path."
+ "%s line %d: invalid shared path."
+ "%s line %d: invalid user path."
+ "%s line %d: missing path."
+ "%s/agent.%s.%ld"
+ "%s/s.%s.%s.%lld.XXXXXXXXXX"
+ "%s/ssh-XXXXXXXXXXXX"
+ "AgentSocketPath"
+ "Enabling compression."
+ "GSSAPI client was not authorized, doing nothing"
+ "OpenSSH_10.6"
+ "OpenSSH_10.6p1"
+ "WARNING: %sconnection%s%s is not using a post-quantum key exchange algorithm: \"%s\""
+ "WarnWeakCrypto"
+ "agent_listener"
+ "agent_listener_cleanup"
+ "agent_listener_shared"
+ "agent_listener_user"
+ "agent_socket_path"
+ "channel %d: closing after %f seconds of inactivity"
+ "channel %d: context missing"
+ "channel %d: new %s [%s] (inactive timeout: %f)"
+ "channel type \"%s\" timeout %f seconds"
+ "created directory %.*s"
+ "crypto_sign_ed25519_verify_detached failed: %d"
+ "expand_pathspec"
+ "failed to create agent socket parent directory"
+ "failed to create temporary directory in \"%s\": %s"
+ "failed to percent-expand agent socket directory"
+ "failed to user-expand agent socket directory"
+ "false"
+ "global channel timeout %f seconds"
+ "kex_check_warn_weak_crypto"
+ "key algorithm not supported"
+ "labeled channel %d as %s (inactive timeout %f)"
+ "max-pk-ok:"
+ "mkdir(\"%.*s\"): %s"
+ "mkdir_path"
+ "no agent path specified"
+ "no-pq-kex"
+ "open(\"%.*s\"): %s"
+ "open(\"/\"): %s"
+ "rekeyed "
+ "removed socket %s"
+ "removed socket directory %s"
+ "rmdir \"%s\": %s"
+ "serialise_pubkey_auth_options"
+ "set_keepalive"
+ "setsockopt SO_KEEPALIVE fd %d: %s"
+ "shared agent socket paths must be absolute"
+ "shared:"
+ "ssh-ed25519-cert-v01@openssh.com,ecdsa-sha2-nistp256-cert-v01@openssh.com,ecdsa-sha2-nistp384-cert-v01@openssh.com,ecdsa-sha2-nistp521-cert-v01@openssh.com,sk-ssh-ed25519-cert-v01@openssh.com,sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,webauthn-sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256-cert-v01@openssh.com,ssh-mldsa44-ed25519-cert,ssh-ed25519,ecdsa-sha2-nistp256,ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,sk-ssh-ed25519@openssh.com,sk-ecdsa-sha2-nistp256@openssh.com,webauthn-sk-ecdsa-sha2-nistp256@openssh.com,rsa-sha2-512,rsa-sha2-256,ssh-mldsa44-ed25519"
+ "ssh-mldsa44-ed25519"
+ "ssh-mldsa44-ed25519-cert"
+ "transport"
+ "unlink \"%s\": %s"
+ "unsupported agent path specification %s"
+ "user:"
+ "user:.ssh/agent"
+ "warn_weak_crypto"
- "%s/%s/s.%s.%s.XXXXXXXXXX"
- ".ssh/agent"
- "Enabling compression at level %d."
- "OpenSSH_10.5"
- "OpenSSH_10.5p1"
- "channel %d: closing after %u seconds of inactivity"
- "channel %d: new %s [%s] (inactive timeout: %u)"
- "channel type \"%s\" timeout %d seconds"
- "created directory %s"
- "crypto_sign_ed25519_open failed: %d"
- "ensure_mkdir"
- "global channel timeout %d seconds"
- "labeled channel %d as %s (inactive timeout %u)"
- "mkdir %s: %s"
- "pubkey_auth_options"
- "setsockopt SO_KEEPALIVE: %.100s"
- "ssh-ed25519-cert-v01@openssh.com,ecdsa-sha2-nistp256-cert-v01@openssh.com,ecdsa-sha2-nistp384-cert-v01@openssh.com,ecdsa-sha2-nistp521-cert-v01@openssh.com,sk-ssh-ed25519-cert-v01@openssh.com,sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,webauthn-sk-ecdsa-sha2-nistp256-cert-v01@openssh.com,rsa-sha2-512-cert-v01@openssh.com,rsa-sha2-256-cert-v01@openssh.com,ssh-ed25519,ecdsa-sha2-nistp256,ecdsa-sha2-nistp384,ecdsa-sha2-nistp521,sk-ssh-ed25519@openssh.com,sk-ecdsa-sha2-nistp256@openssh.com,webauthn-sk-ecdsa-sha2-nistp256@openssh.com,rsa-sha2-512,rsa-sha2-256"
- "ssh-mldsa44-ed25519-cert-v01@openssh.com"
- "ssh-mldsa44-ed25519@openssh.com"
```
