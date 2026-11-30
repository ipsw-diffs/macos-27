## sftp-server

> `/usr/libexec/sftp-server`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`

```diff

-369.60.3.0.0
-  __TEXT.__text: 0xa1e8
+369.61.1.0.0
+  __TEXT.__text: 0xa1f8
   __TEXT.__auth_stubs: 0x690
   __TEXT.__const: 0xf0
-  __TEXT.__cstring: 0x2255
+  __TEXT.__cstring: 0x2271
   __TEXT.__unwind_info: 0x280
   __DATA_CONST.__const: 0x698
   __DATA_CONST.__auth_got: 0x348

   - /usr/lib/libz.1.dylib
   Functions: 127
   Symbols:   113
-  CStrings:  398
+  CStrings:  399
 
Functions:
~ sub_100009788 : 832 -> 844
~ sub_100009ac8 -> sub_100009ad4 : 252 -> 256
CStrings:
+ "key algorithm not supported"
```
