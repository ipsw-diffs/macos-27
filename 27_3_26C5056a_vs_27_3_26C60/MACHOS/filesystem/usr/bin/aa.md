## aa

> `/usr/bin/aa`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`

```diff

 469.60.2.0.0
-  __TEXT.__text: 0x1170c
+  __TEXT.__text: 0x1172c
   __TEXT.__auth_stubs: 0xd80
-  __TEXT.__cstring: 0x64dc
+  __TEXT.__cstring: 0x64f6
   __TEXT.__const: 0xdc
   __TEXT.__oslogstring: 0x31
   __TEXT.__unwind_info: 0x380

   - /usr/lib/libSystem.B.dylib
   Functions: 191
   Symbols:   227
-  CStrings:  647
+  CStrings:  648
 
Functions:
~ sub_100002bf4 : 936 -> 968
CStrings:
+ "Error setting quarantine\n"
```
