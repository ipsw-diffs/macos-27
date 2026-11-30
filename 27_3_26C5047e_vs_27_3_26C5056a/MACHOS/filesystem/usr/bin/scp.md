## scp

> `/usr/bin/scp`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA.__data`

```diff

-369.60.3.0.0
-  __TEXT.__text: 0x1237c
+369.61.1.0.0
+  __TEXT.__text: 0x123f8
   __TEXT.__auth_stubs: 0x6c0
   __TEXT.__const: 0xf0
-  __TEXT.__cstring: 0x3214
+  __TEXT.__cstring: 0x3297
   __TEXT.__unwind_info: 0x380
   __DATA_CONST.__const: 0x68
   __DATA_CONST.__auth_got: 0x360

   - /usr/lib/libz.1.dylib
   Functions: 189
   Symbols:   133
-  CStrings:  541
+  CStrings:  546
 
CStrings:
+ "az"
+ "crh"
+ "key algorithm not supported"
+ "nul byte in filename"
+ "tr"
+ "usage: scp [-346ABCOpqRrTv] [-c cipher] [-D sftp_server_path] [-F ssh_config]\n           [-i identity_file] [-J destination] [-l limit] [-o ssh_option]\n           [-P port] [-S program] [-X sftp_option] source ... target\n"
+ "warning: remote/remote -R copy mode is deprecated and will soon be removed\n"
- "TR"
- "usage: scp [-346ABCOpqRrsTv] [-c cipher] [-D sftp_server_path] [-F ssh_config]\n           [-i identity_file] [-J destination] [-l limit] [-o ssh_option]\n           [-P port] [-S program] [-X sftp_option] source ... target\n"
```
