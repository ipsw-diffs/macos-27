## authopen

> `/usr/libexec/authopen`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__auth_ptr`

```diff

-710.60.3.0.0
-  __TEXT.__text: 0xa6c
-  __TEXT.__auth_stubs: 0x1b0
+710.80.3.0.0
+  __TEXT.__text: 0xa84
+  __TEXT.__auth_stubs: 0x1c0
   __TEXT.__const: 0x38
-  __TEXT.__cstring: 0x301
+  __TEXT.__cstring: 0x311
   __TEXT.__unwind_info: 0x98
-  __DATA_CONST.__auth_got: 0xd8
-  __DATA_CONST.__got: 0x10
+  __DATA_CONST.__auth_got: 0xe0
+  __DATA_CONST.__got: 0x18
   __DATA_CONST.__auth_ptr: 0x8
   __DATA.__common: 0x8
   __DATA.__bss: 0x8
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /usr/lib/libSystem.B.dylib
   Functions: 12
-  Symbols:   32
-  CStrings:  29
+  Symbols:   34
+  CStrings:  30
 
Symbols:
+ __os_xbs_chrooted
+ _unsetenv
Functions:
~ sub_1000006e0 : 800 -> 824
CStrings:
+ "XBS_IS_CHROOTED"
```
