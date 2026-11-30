## ssh-add

> `/usr/bin/ssh-add`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__got`
- `__DATA.__objc_selrefs`

```diff

-369.60.3.0.0
-  __TEXT.__text: 0x2d378
-  __TEXT.__auth_stubs: 0xce0
+369.61.1.0.0
+  __TEXT.__text: 0x2e76c
+  __TEXT.__auth_stubs: 0xd10
   __TEXT.__objc_stubs: 0x180
-  __TEXT.__const: 0x1c090
-  __TEXT.__cstring: 0x30b5
+  __TEXT.__const: 0x8f10
+  __TEXT.__cstring: 0x30c1
   __TEXT.__objc_methname: 0x10f
-  __TEXT.__unwind_info: 0x680
-  __TEXT.__eh_frame: 0x50
+  __TEXT.__unwind_info: 0x698
+  __TEXT.__eh_frame: 0x110
   __DATA_CONST.__const: 0xae0
   __DATA_CONST.__cfstring: 0x60
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__auth_got: 0x678
+  __DATA_CONST.__auth_got: 0x690
   __DATA_CONST.__got: 0xf8
-  __DATA_CONST.__auth_ptr: 0x28
+  __DATA_CONST.__auth_ptr: 0x20
   __DATA.__objc_selrefs: 0x60
   __DATA.__data: 0x14
-  __DATA.__bss: 0x294
+  __DATA.__bss: 0x29c
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/Kerberos.framework/Versions/A/Kerberos

   - /usr/lib/libpam.2.dylib
   - /usr/lib/libresolv.9.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 381
-  Symbols:   250
-  CStrings:  455
+  Functions: 385
+  Symbols:   253
+  CStrings:  456
 
Symbols:
+ _SHA512_Final
+ _SHA512_Init
+ _SHA512_Update
CStrings:
+ "crypto_sign_ed25519_verify_detached failed: %d"
+ "key algorithm not supported"
+ "ssh-mldsa44-ed25519"
+ "ssh-mldsa44-ed25519-cert"
+ "vkKlLNPCcdDTxXE:e:h:H:M:m:Qqs:S:t:A"
- "crypto_sign_ed25519_open failed: %d"
- "ssh-mldsa44-ed25519-cert-v01@openssh.com"
- "ssh-mldsa44-ed25519@openssh.com"
- "vkKlLNCcdDTxXE:e:h:H:M:m:Qqs:S:t:A"
```
