## ssh-agent

> `/usr/bin/ssh-agent`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__const`
- `__DATA_CONST.__got`

```diff

-369.60.3.0.0
-  __TEXT.__text: 0x2eb34
-  __TEXT.__auth_stubs: 0xc60
-  __TEXT.__const: 0x1c0a8
-  __TEXT.__cstring: 0x3e07
-  __TEXT.__unwind_info: 0x608
-  __TEXT.__eh_frame: 0x50
+369.61.1.0.0
+  __TEXT.__text: 0x30ec8
+  __TEXT.__auth_stubs: 0xcb0
+  __TEXT.__const: 0x8f28
+  __TEXT.__cstring: 0x41f2
+  __TEXT.__unwind_info: 0x638
+  __TEXT.__eh_frame: 0x110
   __DATA_CONST.__const: 0xa88
-  __DATA_CONST.__auth_got: 0x630
+  __DATA_CONST.__auth_got: 0x658
   __DATA_CONST.__got: 0x48
-  __DATA_CONST.__auth_ptr: 0x28
+  __DATA_CONST.__auth_ptr: 0x20
   __DATA.__data: 0x18
   __DATA.__common: 0x60
-  __DATA.__bss: 0x671
+  __DATA.__bss: 0x289
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/Kerberos.framework/Versions/A/Kerberos
   - /System/Library/Frameworks/OpenDirectory.framework/Versions/A/OpenDirectory

   - /usr/lib/libpam.2.dylib
   - /usr/lib/libresolv.9.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 353
-  Symbols:   218
-  CStrings:  600
+  Functions: 363
+  Symbols:   223
+  CStrings:  643
 
Symbols:
+ _SHA512_Final
+ _SHA512_Init
+ _SHA512_Update
+ _getpwnam
+ _mkdirat
+ _openat
- _mkdir
CStrings:
+ "%lld"
+ "%s%s%s"
+ "%s/agent.%s.%ld"
+ "%s/s.%s.%s.%lld.XXXXXXXXXX"
+ "NULL replacement for token %s"
+ "No such uid %ld"
+ "No such user %s"
+ "No user exists for uid %lu"
+ "OpenSSH_10.6"
+ "Path too long"
+ "U"
+ "agent_listener"
+ "agent_listener_cleanup"
+ "agent_listener_shared"
+ "agent_listener_user"
+ "cDdksTuUVA:E:a:O:P:t:l"
+ "cleanup %s"
+ "created directory %.*s"
+ "crypto_sign_ed25519_verify_detached failed: %d"
+ "env var ${%s} has no value"
+ "environment variable '%s' missing closing '}'"
+ "expand ${%s} -> '%s'"
+ "expand_pathspec"
+ "failed"
+ "failed to create agent socket parent directory"
+ "failed to create temporary directory in \"%s\": %s"
+ "failed to percent-expand agent socket directory"
+ "failed to user-expand agent socket directory"
+ "h"
+ "key algorithm not supported"
+ "local"
+ "mkdir(\"%.*s\"): %s"
+ "mkdir_path"
+ "no agent path specified"
+ "open(\"%.*s\"): %s"
+ "open(\"/\"): %s"
+ "percent expansion without token list"
+ "percent_expand"
+ "removed socket %s"
+ "removed socket directory %s"
+ "rmdir \"%s\": %s"
+ "shared agent socket paths must be absolute"
+ "shared:"
+ "shared:/tmp"
+ "ssh-mldsa44-ed25519"
+ "ssh-mldsa44-ed25519-cert"
+ "sshbuf_dup_string failed"
+ "sshbuf_put ${}"
+ "sshbuf_put %%-repl"
+ "sshbuf_put_u8 %%"
+ "tilde_expand"
+ "too many keys"
+ "u"
+ "unknown key %%%c"
+ "unlink \"%s\": %s"
+ "unsupported agent path specification %s"
+ "usage: ssh-agent [-c | -s] [-DdU] [-T | -A directory | -a bind_address]\n                 [-E fingerprint_hash] [-O option]\n                 [-P allowed_providers] [-t life]\n       ssh-agent [-U] [-T | -A directory | -a bind_address]\n                 [-E fingerprint_hash] [-O option]\n                 [-P allowed_providers] [-t life] command [arg ...]\n       ssh-agent [-c | -s] -k\n       ssh-agent -u\n       ssh-agent -V\n"
+ "user:"
+ "user:.ssh/agent"
+ "vdollar_percent_expand"
+ "xasprintf failed"
+ "zero-length environment variable"
- "%s/%s/s.%s.%s.XXXXXXXXXX"
- "%s/agent.%ld"
- ".ssh"
- ".ssh/agent"
- "/tmp/ssh-XXXXXXXXXXXX"
- "OpenSSH_10.5"
- "TMPDIR"
- "agent"
- "cDdksTuUVE:a:O:P:t:l"
- "created directory %s"
- "crypto_sign_ed25519_open failed: %d"
- "ensure_mkdir"
- "mkdir %s: %s"
- "mkdtemp: private socket dir"
- "mktemp_proto"
- "ssh-mldsa44-ed25519-cert-v01@openssh.com"
- "ssh-mldsa44-ed25519@openssh.com"
- "template string too short"
- "usage: ssh-agent [-c | -s] [-DdTU] [-a bind_address] [-E fingerprint_hash]\n                 [-O option] [-P allowed_providers] [-t life]\n       ssh-agent [-TU] [-a bind_address] [-E fingerprint_hash] [-O option]\n                 [-P allowed_providers] [-t life] command [arg ...]\n       ssh-agent [-c | -s] -k\n       ssh-agent -u\n       ssh-agent -V\n"
```
