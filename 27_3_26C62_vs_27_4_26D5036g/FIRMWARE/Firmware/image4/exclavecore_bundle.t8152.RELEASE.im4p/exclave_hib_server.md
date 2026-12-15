## exclave_hib_server

> `Firmware/image4/exclavecore_bundle.t8152.RELEASE.im4p/exclave_hib_server`

### Sections with Same Size but Changed Content

- `__TEXT.__eh_frame`
- `__DATA.__data`
- `__DATA.__const`
- `__DATA.__auth_ptr`
- `__DATA.__mod_init_func`

```diff

-1490.61.2.0.0
-  __TEXT.__text: 0x3f478
+1490.80.5.0.0
+  __TEXT.__text: 0x3f460
   __TEXT.__const: 0x1c910
-  __TEXT.__cstring: 0xe291
+  __TEXT.__cstring: 0xe2e9
   __TEXT.__constructor: 0x0
   __TEXT.__init_offsets: 0x0
   __TEXT.__term_offsets: 0x0

   __PDATA.__shared_cache: 0x0
   Functions: 16
   Symbols:   4
-  CStrings:  1258
+  CStrings:  1257
 
Functions:
~ sub_800ccb0 : 7476 -> 7480
~ sub_800e9e4 -> sub_800e9e8 : 124900 -> 124960
~ sub_80323e0 -> sub_8032420 : 40152 -> 40064
CStrings:
+ "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/ExclavePlatform_services_exclavecore/xrt/xrt/include/thread.h"
+ "__span_destroy"
+ "xrt__thread_assign_ecid"
- "Unexpected L4_Error: %s(%zu) err='L4_Ec_SetId(new_thread->ec, new_thread->thread_info.ecid)'"
- "_span_destroy"
- "_thread_configure"
- "xrt__thread_context_create"
```
