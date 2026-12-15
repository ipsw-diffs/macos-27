## SymptomEvaluator

> `/System/Library/PrivateFrameworks/Symptoms.framework/Versions/A/Frameworks/SymptomEvaluator.framework/Versions/A/SymptomEvaluator`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`

```diff

-2394.60.12.0.0
-  __TEXT.__text: 0x1f39d8
-  __TEXT.__objc_methlist: 0x125dc
+2394.80.2.0.0
+  __TEXT.__text: 0x1f3d80
+  __TEXT.__objc_methlist: 0x1260c
   __TEXT.__cstring: 0x1baff
   __TEXT.__const: 0xf10
-  __TEXT.__oslogstring: 0x2ad55
+  __TEXT.__oslogstring: 0x2adc5
   __TEXT.__gcc_except_tab: 0x31f8
   __TEXT.__dlopen_cstrs: 0x56
   __TEXT.__swift5_typeref: 0x38d

   __TEXT.__swift_as_ret: 0x68
   __TEXT.__swift_as_cont: 0x78
   __TEXT.evaluator_cfg: 0x664b
-  __TEXT.__unwind_info: 0x6e48
+  __TEXT.__unwind_info: 0x6e58
   __TEXT.__eh_frame: 0x7d8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x138
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xa0e0
+  __DATA_CONST.__objc_selrefs: 0xa100
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x480
   __DATA_CONST.__objc_arraydata: 0xc8
   __DATA_CONST.__got: 0xd30
   __AUTH_CONST.__const: 0x54f0
   __AUTH_CONST.__cfstring: 0x16780
-  __AUTH_CONST.__objc_const: 0x2e248
+  __AUTH_CONST.__objc_const: 0x2e268
   __AUTH_CONST.__objc_intobj: 0x630
   __AUTH_CONST.__objc_dictobj: 0xc8
   __AUTH_CONST.__objc_doubleobj: 0x20

   __AUTH_CONST.__auth_got: 0x1420
   __AUTH.__objc_data: 0xbd8
   __AUTH.__data: 0xc8
-  __DATA.__objc_ivar: 0x1f44
+  __DATA.__objc_ivar: 0x1f48
   __DATA.__data: 0x18b0
   __DATA.__crash_info: 0x148
   __DATA.__bss: 0xdb8

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 9532
-  Symbols:   18535
-  CStrings:  8494
+  Functions: 9538
+  Symbols:   18547
+  CStrings:  8496
 
Symbols:
+ -[NetworkAnalyticsEngine _elevateWiFiLoadedLqmOnFreshL2Evidence]
+ -[NetworkAnalyticsEngine _forgetWiFiL2Averages]
+ -[NetworkAnalyticsEngine _restoreElevatedWiFiLoadedLqm]
+ -[NetworkAnalyticsEngine _setRealTimeLqm:onInterfaceType:]
+ GCC_except_table181
+ GCC_except_table185
+ GCC_except_table207
+ GCC_except_table208
+ GCC_except_table216
+ GCC_except_table217
+ GCC_except_table271
+ GCC_except_table300
+ GCC_except_table311
+ GCC_except_table91
+ _OBJC_IVAR_$_NetworkAnalyticsEngine.wifiL2ElevationRetried
+ ___61-[NetworkAnalyticsEngine wifiShim_L2NewMetrics:forInterface:]_block_invoke_2
+ ___block_descriptor_80_e8_32s40r48r_e5_v8?0l
+ ___copy_helper_block_e8_32s40r48r
+ _objc_msgSend$_elevateWiFiLoadedLqmOnFreshL2Evidence
+ _objc_msgSend$_forgetWiFiL2Averages
+ _objc_msgSend$_restoreElevatedWiFiLoadedLqm
- GCC_except_table171
- GCC_except_table175
- GCC_except_table179
- GCC_except_table193
- GCC_except_table201
- GCC_except_table264
- GCC_except_table294
- GCC_except_table305
- ___block_descriptor_64_e8_32s_e5_v8?0l
CStrings:
+ "Not restoring Wi-Fi loaded LQM: no epoch"
+ "Not retrying Wi-Fi loaded LQM elevation: driver LQM %d, loaded LQM %d"
```
