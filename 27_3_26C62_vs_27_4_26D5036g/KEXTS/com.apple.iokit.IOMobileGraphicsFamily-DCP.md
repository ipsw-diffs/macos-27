## com.apple.iokit.IOMobileGraphicsFamily-DCP

> `com.apple.iokit.IOMobileGraphicsFamily-DCP`

```diff

-700.51.12.7.0
-  __TEXT.__cstring: 0x5987
+700.52.2.2.0
+  __TEXT.__cstring: 0x5b3c
   __TEXT.__const: 0x3588
-  __TEXT_EXEC.__text: 0x2c5f0
+  __TEXT_EXEC.__text: 0x2cbd8
   __TEXT_EXEC.__auth_stubs: 0xf40
   __DATA.__data: 0xe8
   __DATA.__common: 0x2720
-  __DATA.__bss: 0x38
+  __DATA.__bss: 0x40
   __DATA_CONST.__mod_init_func: 0x30
   __DATA_CONST.__mod_term_func: 0x30
-  __DATA_CONST.__const: 0x2d90
+  __DATA_CONST.__const: 0x2db0
   __DATA_CONST.__kalloc_type: 0x8c0
   __DATA_CONST.__kalloc_var: 0x2d0
   __DATA_CONST.__auth_got: 0x7a0
   __DATA_CONST.__got: 0x130
   __DATA_CONST.__auth_ptr: 0x8
-  Functions: 805
-  Symbols:   1437
-  CStrings:  522
+  Functions: 814
+  Symbols:   1447
+  CStrings:  532
 
Symbols:
+ __ZL27g_dual_pipe_frame_info_mode
+ __ZN21IOMobileFramebufferAP20set_dart_display_refEb
+ __ZN21IOMobileFramebufferAP25crc_notify_dispatch_gatedEPK12SwapInfoBlob
+ __ZN21IOMobileFramebufferAP29get_dual_pipe_frame_info_modeEv
+ __ZN21IOMobileFramebufferAP31dispatch_extra_frame_info_gatedEPK12SwapInfoBlob
+ __ZN21IOMobileFramebufferAP32frame_info_notify_dispatch_gatedEPK12SwapInfoBlob
+ __ZN21IOMobileFramebufferAP39dispatch_frame_info_after_release_gatedEjPK12SwapInfoBlobjb
+ __ZN21IOMobileFramebufferAP42release_dart_display_ref_if_controller_offEv
+ __ZN21IOMobileFramebufferAP43is_frame_info_deferred_until_released_gatedEv
+ __ZNK21IOMobileFramebufferAP27is_dart_display_ref_trackedEv
+ __ZZ21notify_event_callbackP8OSObjectP20IOSurfaceSharedEventyyE21kalloc_type_view_8158
+ __ZZN21IOMobileFramebufferAP13spinner_setupEvE21kalloc_type_view_6793
+ __ZZN21IOMobileFramebufferAP13spinner_setupEvE21kalloc_type_view_6841
+ __ZZN21IOMobileFramebufferAP16spinner_teardownEvE21kalloc_type_view_6847
+ __ZZN21IOMobileFramebufferAP16spinner_teardownEvE21kalloc_type_view_6876
+ __ZZN21IOMobileFramebufferAP17shared_event_waitEPN5IOMFB2AP11SharedEventEP9IOSurfaceP18IOMFBSwapIORequestjjb27IOMFBSharedEventTraceSourcebE21kalloc_type_view_8288
+ __ZZN21IOMobileFramebufferAP18flush_cached_stateEvE21kalloc_type_view_2658
+ __ZZN21IOMobileFramebufferAP18flush_cached_stateEvE21kalloc_type_view_2678
+ __ZZN21IOMobileFramebufferAP25shared_event_signal_abortEPN5IOMFB2AP11SharedEventEP9IOSurfacejjb27IOMFBSharedEventTraceSourceE21kalloc_type_view_8419
+ __ZZN21IOMobileFramebufferAP4stopEP9IOServiceE21kalloc_type_view_1231
+ __ZZN21IOMobileFramebufferAP4stopEP9IOServiceE21kalloc_type_view_1237
+ __ZZN21IOMobileFramebufferAP5startEP9IOServiceE20kalloc_type_view_792
+ __ZZN21IOMobileFramebufferAP5startEP9IOServiceE20kalloc_type_view_805
+ __ZZN21IOMobileFramebufferAP5startEP9IOServiceE20kalloc_type_view_810
- __ZZ21notify_event_callbackP8OSObjectP20IOSurfaceSharedEventyyE21kalloc_type_view_8016
- __ZZN21IOMobileFramebufferAP13spinner_setupEvE21kalloc_type_view_6651
- __ZZN21IOMobileFramebufferAP13spinner_setupEvE21kalloc_type_view_6699
- __ZZN21IOMobileFramebufferAP16spinner_teardownEvE21kalloc_type_view_6705
- __ZZN21IOMobileFramebufferAP16spinner_teardownEvE21kalloc_type_view_6734
- __ZZN21IOMobileFramebufferAP17shared_event_waitEPN5IOMFB2AP11SharedEventEP9IOSurfaceP18IOMFBSwapIORequestjjb27IOMFBSharedEventTraceSourcebE21kalloc_type_view_8146
- __ZZN21IOMobileFramebufferAP18flush_cached_stateEvE21kalloc_type_view_2623
- __ZZN21IOMobileFramebufferAP18flush_cached_stateEvE21kalloc_type_view_2643
- __ZZN21IOMobileFramebufferAP25shared_event_signal_abortEPN5IOMFB2AP11SharedEventEP9IOSurfacejjb27IOMFBSharedEventTraceSourceE21kalloc_type_view_8277
- __ZZN21IOMobileFramebufferAP4stopEP9IOServiceE21kalloc_type_view_1219
- __ZZN21IOMobileFramebufferAP4stopEP9IOServiceE21kalloc_type_view_1225
- __ZZN21IOMobileFramebufferAP5startEP9IOServiceE20kalloc_type_view_780
- __ZZN21IOMobileFramebufferAP5startEP9IOServiceE20kalloc_type_view_781
- __ZZN21IOMobileFramebufferAP5startEP9IOServiceE20kalloc_type_view_798
CStrings:
+ "%s: async swap %u updates PBL 0x%x / SCL cursor %d, submitting as sync"
+ "DualPipeFrameInfoMode"
+ "IOMFB_POWER_DART: display off at AP start, releasing display DART ref globalIdx=%u refCount=%d"
+ "IOMFB_POWER_DART: dropping duplicate display DART %s globalIdx=%u refCount=%d"
+ "async_swap_validate"
+ "dual-pipe Frame Info mode %u rejected: valid values are 0 to %u"
+ "dual-pipe Frame Info mode changed from %u to %u"
+ "iomfb_skip_dart_power_off"
+ "release"
+ "take"
```
