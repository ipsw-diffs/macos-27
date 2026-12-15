## socket

> `/System/Library/Templates/Data/usr/libexec/cups/backend/socket`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`

```diff

-532.5.0.0.0
-  __TEXT.__text: 0x34a4
+532.6.0.0.0
+  __TEXT.__text: 0x34fc
   __TEXT.__auth_stubs: 0x440
   __TEXT.__const: 0x33c
-  __TEXT.__cstring: 0xf92
+  __TEXT.__cstring: 0xf9b
   __TEXT.__unwind_info: 0x90
   __DATA_CONST.__const: 0x3e0
   __DATA_CONST.__auth_got: 0x220

   - /usr/lib/libcups.2.dylib
   Functions: 11
   Symbols:   73
-  CStrings:  201
+  CStrings:  203
 
Functions:
~ sub_10000257c : 3556 -> 3644
CStrings:
+ "%s%d"
+ "%s-1"
+ ","
- "-1"
```
