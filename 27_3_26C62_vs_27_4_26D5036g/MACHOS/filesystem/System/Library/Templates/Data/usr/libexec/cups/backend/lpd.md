## lpd

> `/System/Library/Templates/Data/usr/libexec/cups/backend/lpd`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`

```diff

-532.5.0.0.0
-  __TEXT.__text: 0x471c
+532.6.0.0.0
+  __TEXT.__text: 0x4774
   __TEXT.__auth_stubs: 0x570
-  __TEXT.__cstring: 0x13d9
+  __TEXT.__cstring: 0x13e2
   __TEXT.__const: 0x32c
   __TEXT.__unwind_info: 0xb0
   __DATA_CONST.__const: 0x3e0

   - /usr/lib/libcups.2.dylib
   Functions: 17
   Symbols:   93
-  CStrings:  243
+  CStrings:  245
 
Functions:
~ sub_1000037a4 : 3556 -> 3644
CStrings:
+ "%s%d"
+ "%s-1"
+ ","
- "-1"
```
