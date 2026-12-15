## exclave_pmm_exclave

> `Firmware/image4/exclavecore_bundle.t8142.RELEASE.restore.im4p/exclave_pmm_exclave`

### Sections with Same Size but Changed Content

- `__TEXT.__eh_frame`
- `__DATA.__const`
- `__DATA.__data`
- `__DATA.__auth_ptr`
- `__DATA.__mod_init_func`

```diff

-1490.61.2.0.0
-  __TEXT.__text: 0x4d65c
+1490.80.5.0.0
+  __TEXT.__text: 0x4d644
   __TEXT.__const: 0x1d140
-  __TEXT.__cstring: 0x125f2
+  __TEXT.__cstring: 0x1264a
   __TEXT.__constructor: 0x0
   __TEXT.__init_offsets: 0x0
   __TEXT.__term_offsets: 0x0

   __DATA_CONST.__mod_term_func: 0x0
   __PDATA.__mod_init_func: 0x0
   __PDATA.__shared_cache: 0x0
-  Functions: 1214
+  Functions: 1213
   Symbols:   4
-  CStrings:  1536
+  CStrings:  1535
 
CStrings:
+ "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/ExclaveCore.MacOSX.platform/Developer/SDKs/ExclaveCore.MacOSX27.4.Internal.sdk/System/ExclaveCore/System/Library/Frameworks/xrt.framework/Headers/thread.h"
+ "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/ExclavePlatform_services_exclavecore/xrt/xrt/include/thread.h"
+ "__span_destroy"
+ "xrt__thread_assign_ecid"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/ExclaveCore.MacOSX.platform/Developer/SDKs/ExclaveCore.MacOSX27.3.Internal.sdk/System/ExclaveCore/System/Library/Frameworks/xrt.framework/Headers/thread.h"
- "Unexpected L4_Error: %s(%zu) err='L4_Ec_SetId(new_thread->ec, new_thread->thread_info.ecid)'"
- "_span_destroy"
- "_thread_configure"
- "xrt__thread_context_create"
```
