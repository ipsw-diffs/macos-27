## exclave_sharedcache

> `Firmware/image4/exclavecore_bundle.t8152.RELEASE.im4p/exclave_sharedcache`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift5_types2`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_entry`
- `__TEXT.__chain_fixups`
- `__DATA.__mod_init_func`
- `__DATA.__auth_ptr`
- `__DATA.__shared_cache`
- `__DATA.__got`
- `__PDATA.__auth_ptr`
- `__PDATA.__const`
- `__PDATA.__mod_init_func`
- `__PDATA.__data`
- `__PDATA.__shared_cache`

```diff

-1777.60.18.0.1
-  __TEXT.__text: 0xdd4730
+1777.80.5.0.0
+  __TEXT.__text: 0xddc540
   __TEXT.__lcxx_override: 0xd0
-  __TEXT.__cstring: 0xaa9d1
+  __TEXT.__cstring: 0xaae01
   __TEXT.__const: 0x1a48a4
-  __TEXT.__swift5_typeref: 0x2b59e
-  __TEXT.__swift5_reflstr: 0x404e8
-  __TEXT.__swift5_assocty: 0xefb8
-  __TEXT.__swift5_fieldmd: 0x61828
-  __TEXT.__constg_swiftt: 0x65338
+  __TEXT.__swift5_typeref: 0x2b58c
+  __TEXT.__swift5_reflstr: 0x413a8
+  __TEXT.__swift5_assocty: 0xefa0
+  __TEXT.__swift5_fieldmd: 0x61be8
+  __TEXT.__constg_swiftt: 0x65430
   __TEXT.__swift5_protos: 0x1290
-  __TEXT.__swift5_proto: 0xa048
-  __TEXT.__swift5_types: 0x6290
+  __TEXT.__swift5_proto: 0xa04c
+  __TEXT.__swift5_types: 0x628c
   __TEXT.__swift5_types2: 0xc4
-  __TEXT.__swift5_builtin: 0x2828
-  __TEXT.__swift5_capture: 0x3690
+  __TEXT.__swift5_builtin: 0x27c4
+  __TEXT.__swift5_capture: 0x367c
   __TEXT.__objc_methtype: 0x2f6
   __TEXT.__swift5_mpenum: 0xefc
   __TEXT.__swift_as_entry: 0x17cc
   __TEXT.__swift_as_ret: 0x1b0c
   __TEXT.__swift_as_cont: 0x3484
-  __TEXT.__oslogstring: 0x71d7
+  __TEXT.__oslogstring: 0x7377
   __TEXT.__swift5_entry: 0x8
   __TEXT.__constructor: 0x0
   __TEXT.__init_offsets: 0x0

   __TEXT.__term_offsets: 0x0
   __TEXT.__thread_starts: 0x0
   __TEXT.__chain_fixups: 0x130
-  __TEXT.__eh_frame: 0x7ac10
-  __DATA.__TIGHTBEAM_VT: 0x1200
-  __DATA.__TIGHTBEAM: 0x4b0
-  __DATA.__const: 0xee290
-  __DATA.__data: 0x518e8
+  __TEXT.__eh_frame: 0x7abb0
+  __DATA.__TIGHTBEAM_VT: 0x1230
+  __DATA.__TIGHTBEAM: 0x4b8
+  __DATA.__const: 0xee2c8
+  __DATA.__data: 0x51a58
   __DATA.__mod_init_func: 0x40
   __DATA.__ENDPOINTS: 0x1bee5
   __DATA.__auth_ptr: 0x6508

   __DATA.__mod_term_func: 0x0
   __DATA.__thread_data: 0x0
   __DATA.__thread_bss: 0x30
-  __DATA.__bss: 0x24fd0
+  __DATA.__bss: 0x24ed0
   __DATA.__common: 0x26f1
   __PDATA.__auth_ptr: 0x280
   __PDATA.__const: 0x69a0

   __DATA_CONST.__mod_term_func: 0x0
   Functions: 1362
   Symbols:   1
-  CStrings:  15663
+  CStrings:  15693
 
Functions:
~ sub_8020ca0 : 14632 -> 14636
~ sub_80245c8 -> sub_80245cc : 432788 -> 433024
~ sub_808e05c -> sub_808e14c : 173372 -> 173700
~ sub_80b8710 -> sub_80b8948 : 240 -> 184
~ sub_8217314 -> sub_8217514 : 346248 -> 346500
~ sub_84f3044 -> sub_84f3340 : 263668 -> 263948
~ sub_8535d94 -> sub_85361a8 : 1366068 -> 1392068
~ sub_87c9ab0 -> sub_87d0454 : 497776 -> 496232
~ sub_889ddf4 -> sub_88a4190 : 24700 -> 24696
~ sub_892de28 -> sub_89341c0 : 16276 -> 16280
~ sub_89eb62c -> sub_89f19c8 : 9348 -> 9352
~ sub_89ff650 -> sub_8a059f0 : 915900 -> 915904
~ sub_8b61fe4 -> sub_8b68388 : 1440 -> 1436
~ sub_8bbdf20 -> sub_8bc42c0 : 307692 -> 307784
~ sub_8c09ea0 -> sub_8c1029c : 858948 -> 862400
~ sub_8d16190 -> sub_8d1d308 : 122604 -> 122984
~ sub_8d45b50 -> sub_8d4ce44 : 210472 -> 210476
~ sub_8d8e5c0 -> sub_8d958b8 : 264376 -> 267216
CStrings:
+ "\t\tSCA Indicator: Periodic Check: algorithm did not run yet"
+ "\tSCA detection failed: notifying XNU (sca_detection_failure)"
+ " denial notification: "
+ " larger capture fell back to baseline"
+ "$JgExclaveIndicatorControllerComponent.ExclaveIndicatorController.init(allowInternalEICSecurityPolicies:isRestore:exAudioArbiter:osLog:exHealthCheck:scAOP:buttonDetection:crashDetection:sepVariables:voiceTriggerEvent:prox:exBrightPIL:bufferArbiter:accessoryIndicatorTimestampGetter:ttrDaemonNotification:requestForwarding:medinaState:cameraControl:altDaemonNotification:exHealthCheckB:altDaemonNotificationB:micViolationNotification:camViolationNotification:)"
+ ") scaCaptureOffset:("
+ ", capturing region only"
+ "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/ExclaveCore.MacOSX.platform/Developer/SDKs/ExclaveCore.MacOSX27.4.Internal.sdk/System/ExclaveCore/System/Library/Frameworks/xrt.framework/Headers/thread.h"
+ "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/ExclavePlatform_exclavecore/xrt/xrt/include/thread.h"
+ "/^sdk/System/ExclaveCore/System/Library/Frameworks/xrt.framework/Headers/thread.h"
+ "/^sdk/System/ExclaveCore/usr/local/standalone/RTKit/usr/include/protocols/mbi_tightbeam_protocol.h"
+ "@(#)VERSION:ExclaveOS Image4 Framework Version 7.0.0: Fri Dec  4 20:16:10 PST 2026; root:AppleImage4_exclavecore-374~20657/ExclaveImage4/RELEASE_ARM64E"
+ "Already visited asid "
+ "Build Date: Fri Dec  4 19:58:04 PST 2026"
+ "Cannot retype signature frame at "
+ "ExclaveOS Image4 Framework Version 7.0.0: Fri Dec  4 20:16:10 PST 2026; root:AppleImage4_exclavecore-374~20657/ExclaveImage4/RELEASE_ARM64E"
+ "ExclaveSISP-6.301.1"
+ "Failed to notify corerepaird of strobe start for display "
+ "Failed to return page "
+ "Force Alt Indicator = "
+ "Force Alt Indicator B = "
+ "Force TCON Threshold Exceeded B = "
+ "No frame permissions for file offset "
+ "No signature covers file offset "
+ "Notified corerepaird of strobe start for display "
+ "SCA verification algorithm bailed, failing SCA health"
+ "SCA: capture area ("
+ "SCA: larger capture not possible for region "
+ "SCA: larger capture not possible for region (%hu, %hu) [%hux%hu], capturing region only"
+ "SCA: ref-verify plumbed: region:"
+ "VIOLATION: Denying sensor access until reboot due to MOT violation"
+ "VerificationAlgorithmContext.updateSCLBuffer: releasing preparedIndicator="
+ "Wed Dec  9 20:27:29 PST 2026"
+ "[EXDisplayPipe] exdisp_sca_vlib_disable = "
+ "[EXDisplayPipe] exdisp_sca_vlib_disable = %{bool}d"
+ "[SecureM3Handler] ERROR cursor policy write failed, VO "
+ "[SecureM3Handler] ERROR cursor policy write failed, VO %{bool}d"
+ "]\n  siriActivatedMic: lookback="
+ "] regionOffset:("
+ "__span_destroy"
+ "addSignatureFrame(for:at:from:)"
+ "could not release a frame owned by FrameBank: "
+ "deposit over an entry with no frame"
+ "exdisp_sca_vlib_disable"
+ "first deposit over a live entry"
+ "ms latencyBuckets=["
+ "ms usedBuckets=["
+ "no signature covers offset "
+ "octopus_force_alt_indicator_b"
+ "octopus_force_tcon_threshold_exceeded_b"
+ "retypePages(_:from:using:)"
+ "signature covered "
+ "wholeChunks(startFrame:n:)"
+ "xrt__thread_assign_ecid"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/ExclaveCore.MacOSX.platform/Developer/SDKs/ExclaveCore.MacOSX27.3.Internal.sdk/System/ExclaveCore/System/Library/Frameworks/xrt.framework/Headers/thread.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/ExclaveCore.MacOSX.platform/Developer/SDKs/ExclaveCore.MacOSX27.3.Internal.sdk/System/ExclaveCore/usr/local/standalone/RTKit/usr/include/protocols/mbi_tightbeam_protocol.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/ExclaveStackshot_exclavecore/StackshotDelegateComponent/stackshot_delegate.c"
- "@(#)VERSION:ExclaveOS Image4 Framework Version 7.0.0: Sat Nov 14 18:22:27 PST 2026; root:AppleImage4_exclavecore-374~20402/ExclaveImage4/RELEASE_ARM64E"
- "Build Date: Sat Nov 14 17:12:18 PST 2026"
- "ExclaveOS Image4 Framework Version 7.0.0: Sat Nov 14 18:22:27 PST 2026; root:AppleImage4_exclavecore-374~20402/ExclaveImage4/RELEASE_ARM64E"
- "ExclaveSISP-6.203"
- "Failed to free frames, "
- "Failed to notify corerepaird of strobe start"
- "Notified corerepaird of strobe start"
- "Sat Nov 14 19:03:30 PST 2026"
- "Unexpected L4_Error: %s(%zu) err='L4_Ec_SetId(new_thread->ec, new_thread->thread_info.ecid)'"
- "VerificationAlgorithmContext.cleanup: destroying preparedIndicator="
- "VerificationAlgorithmContext.deinit: destroying preparedIndicator="
- "VerificationAlgorithmContext.updateSCLBuffer: destroying preparedIndicator="
- "_span_destroy"
- "_thread_configure"
- "exdisp_sca_vlib_enable"
- "get_thread_info"
- "mtx_lock() failed"
- "mtx_unlock() failed"
- "releaseFrameToXnu(_:using:)"
- "signature only covered "
- "xrt__thread_context_create"
```
