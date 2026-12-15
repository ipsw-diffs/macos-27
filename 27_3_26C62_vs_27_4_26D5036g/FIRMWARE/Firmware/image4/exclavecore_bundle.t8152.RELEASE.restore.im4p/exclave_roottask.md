## exclave_roottask

> `Firmware/image4/exclavecore_bundle.t8152.RELEASE.restore.im4p/exclave_roottask`

### Sections with Same Size but Changed Content

- `__TEXT.__swift5_entry`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift5_types2`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__chain_fixups`
- `__DATA.__shared_cache`
- `__DATA.__mod_init_func`
- `__DATA.__auth_ptr`
- `__DATA.__got`
- `__DATA.__thread_vars`

```diff

-1490.61.2.0.0
-  __TEXT.__text: 0x4f4000
+1490.80.5.0.0
+  __TEXT.__text: 0x4f4398
   __TEXT.__lcxx_override: 0xd0
-  __TEXT.__const: 0xf2930
-  __TEXT.__cstring: 0x3ea32
-  __TEXT.__swift5_typeref: 0xd158
-  __TEXT.__swift5_capture: 0x15c4
+  __TEXT.__const: 0xf28b0
+  __TEXT.__cstring: 0x3e9c2
+  __TEXT.__swift5_typeref: 0xd118
+  __TEXT.__swift5_capture: 0x15b0
   __TEXT.__swift5_entry: 0x8
-  __TEXT.__swift5_reflstr: 0xb3ec
-  __TEXT.__swift5_assocty: 0x7448
-  __TEXT.__swift5_fieldmd: 0x12734
-  __TEXT.__constg_swiftt: 0x1659c
-  __TEXT.__swift5_builtin: 0xeec
+  __TEXT.__swift5_reflstr: 0xb3ac
+  __TEXT.__swift5_assocty: 0x7430
+  __TEXT.__swift5_fieldmd: 0x126cc
+  __TEXT.__constg_swiftt: 0x16540
+  __TEXT.__swift5_builtin: 0xe9c
   __TEXT.__swift5_mpenum: 0x534
   __TEXT.__swift5_protos: 0x49c
-  __TEXT.__swift5_proto: 0x2ecc
-  __TEXT.__swift5_types: 0x15b0
+  __TEXT.__swift5_proto: 0x2ed0
+  __TEXT.__swift5_types: 0x15a4
   __TEXT.__swift5_types2: 0x58
   __TEXT.__objc_methtype: 0x246
   __TEXT.__swift_as_entry: 0x230

   __TEXT.__term_offsets: 0x0
   __TEXT.__thread_starts: 0x0
   __TEXT.__chain_fixups: 0x80
-  __TEXT.__eh_frame: 0x2239c
-  __DATA.__data: 0xd020
+  __TEXT.__eh_frame: 0x222f4
+  __DATA.__data: 0xd000
   __DATA.__shared_cache: 0x70
   __DATA.__mod_init_func: 0x58
   __DATA.__auth_ptr: 0x1188
-  __DATA.__const: 0x35a80
+  __DATA.__const: 0x35928
   __DATA.__ENDPOINTS: 0xa46
   __DATA.__DEVICETREE: 0x30
   __DATA.__got: 0x190

   __DATA.__thread_data: 0x0
   __DATA.__thread_bss: 0x20
   __DATA.__common: 0x21ff1
-  __DATA.__bss: 0x1ae48
+  __DATA.__bss: 0x1ad48
   __DATA_CONST.__mod_init_func: 0x0
   __DATA_CONST.__mod_term_func: 0x0
   __PDATA.__mod_init_func: 0x0
   __PDATA.__shared_cache: 0x0
   Functions: 837
   Symbols:   29
-  CStrings:  6127
+  CStrings:  6124
 
Functions:
~ sub_c0068284 : 239068 -> 239316
~ sub_c00a2870 -> sub_c00a2968 : 7868 -> 7872
~ sub_c00a472c -> sub_c00a4828 : 57096 -> 57092
~ sub_c013e218 -> sub_c013e310 : 98832 -> 98824
~ sub_c01565a0 -> sub_c0156690 : 224 -> 240
~ sub_c015dc48 -> sub_c015dd48 : 484596 -> 485384
~ sub_c04e3004 -> sub_c04e3418 : 2148 -> 2156
~ sub_c04e5de0 -> sub_c04e61fc : 57552 -> 57420
CStrings:
+ "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/ExclaveCore.MacOSX.platform/Developer/SDKs/ExclaveCore.MacOSX27.4.Internal.sdk/System/ExclaveCore/System/Library/Frameworks/xrt.framework/Headers/thread.h"
+ "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/ExclavePlatform_services_exclavecore/xrt/xrt/include/thread.h"
+ "Already visited asid "
+ "__span_destroy"
+ "xrt__thread_assign_ecid"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/ExclaveCore.MacOSX.platform/Developer/SDKs/ExclaveCore.MacOSX27.3.Internal.sdk/System/ExclaveCore/System/Library/Frameworks/xrt.framework/Headers/thread.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/ExclaveStackshot_exclavecore/StackshotDelegateComponent/stackshot_delegate.c"
- "Unexpected L4_Error: %s(%zu) err='L4_Ec_SetId(new_thread->ec, new_thread->thread_info.ecid)'"
- "_span_destroy"
- "_thread_configure"
- "get_thread_info"
- "thread"
- "xrt__thread_context_create"
```
