## cupsd

> `/usr/sbin/cupsd`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`

```diff

-532.5.0.0.0
-  __TEXT.__text: 0x3f760
+532.6.0.0.0
+  __TEXT.__text: 0x3f7d0
   __TEXT.__auth_stubs: 0x1f20
-  __TEXT.__cstring: 0x10c71
+  __TEXT.__cstring: 0x10c8c
   __TEXT.__const: 0x340
   __TEXT.__oslogstring: 0x6b
   __TEXT.__unwind_info: 0x698

   - /usr/lib/libz.1.dylib
   Functions: 392
   Symbols:   532
-  CStrings:  2613
+  CStrings:  2614
 
Functions:
~ sub_10001b7fc : 2376 -> 2384
~ sub_10003b74c -> sub_10003b754 : 116 -> 120
~ sub_10003b7c0 -> sub_10003b7cc : 1044 -> 1144
CStrings:
+ "Status line truncated: %s."
```
