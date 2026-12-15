## libcryptex.dylib

> `/usr/lib/libcryptex.dylib`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`

```diff

-761.60.9.0.0
-  __TEXT.__text: 0x28f80
+761.80.8.0.0
+  __TEXT.__text: 0x28fe4
   __TEXT.__objc_methlist: 0x480
   __TEXT.__const: 0x840
   __TEXT.__gcc_except_tab: 0xce0
   __TEXT.__cstring: 0x2185
   __TEXT.__oslogstring: 0x4966
-  __TEXT.__unwind_info: 0x850
+  __TEXT.__unwind_info: 0x858
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   - /usr/lib/libcryptex_interface.dylib
   - /usr/lib/libimage4.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 529
-  Symbols:   1087
+  Functions: 530
+  Symbols:   1088
   CStrings:  697
 
Symbols:
+ __cryptex_msm_copy_list_lossy
Functions:
~ _cryptex_copy_list_4MSM : 512 -> 324
+ __cryptex_msm_copy_list_lossy
CStrings:
+ "761.80.8"
+ "@(#)VERSION:Darwin Cryptex Interface Version 2.0.0: Wed Dec  2 04:57:46 PST 2026; root:libcryptex-761.80.8~44/libcryptex/RELEASE_ARM64E"
+ "Darwin Cryptex Interface Version 2.0.0: Wed Dec  2 04:57:46 PST 2026; root:libcryptex-761.80.8~44/libcryptex/RELEASE_ARM64E"
- "761.60.9"
- "@(#)VERSION:Darwin Cryptex Interface Version 2.0.0: Sat Nov 14 19:39:53 PST 2026; root:libcryptex-761.60.9~48/libcryptex/RELEASE_ARM64E"
- "Darwin Cryptex Interface Version 2.0.0: Sat Nov 14 19:39:53 PST 2026; root:libcryptex-761.60.9~48/libcryptex/RELEASE_ARM64E"
```
