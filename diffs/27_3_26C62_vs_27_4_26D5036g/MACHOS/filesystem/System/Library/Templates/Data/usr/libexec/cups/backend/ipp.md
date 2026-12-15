## ipp

> `/System/Library/Templates/Data/usr/libexec/cups/backend/ipp`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`

```diff

-532.5.0.0.0
-  __TEXT.__text: 0x8de4
+532.6.0.0.0
+  __TEXT.__text: 0x8e3c
   __TEXT.__auth_stubs: 0xb80
   __TEXT.__const: 0x344
-  __TEXT.__cstring: 0x2e5f
+  __TEXT.__cstring: 0x2e66
   __TEXT.__unwind_info: 0xe0
   __DATA_CONST.__const: 0x650
   __DATA_CONST.__auth_got: 0x5c0

   - /usr/lib/libcups.2.dylib
   Functions: 29
   Symbols:   195
-  CStrings:  503
+  CStrings:  504
 
Functions:
~ sub_100007f0c : 3556 -> 3644
CStrings:
+ "%s%d"
+ "%s-1"
- "-1"
```
