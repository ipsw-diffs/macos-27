## exclave_sharedcache

> `Firmware/image4/exclavecore_bundle.t8140.RELEASE.im4p/exclave_sharedcache`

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
-  __TEXT.__text: 0xde0474
+1777.80.5.0.0
+  __TEXT.__text: 0xde830c
   __TEXT.__lcxx_override: 0xe4
-  __TEXT.__cstring: 0xa88b1
+  __TEXT.__cstring: 0xa8ce1
   __TEXT.__const: 0x1d1cf4
-  __TEXT.__swift5_typeref: 0x2ad4e
-  __TEXT.__swift5_reflstr: 0x45778
-  __TEXT.__swift5_assocty: 0xe860
-  __TEXT.__swift5_fieldmd: 0x6efcc
-  __TEXT.__constg_swiftt: 0x6669c
+  __TEXT.__swift5_typeref: 0x2ad3c
+  __TEXT.__swift5_reflstr: 0x46638
+  __TEXT.__swift5_assocty: 0xe848
+  __TEXT.__swift5_fieldmd: 0x6f38c
+  __TEXT.__constg_swiftt: 0x66794
   __TEXT.__swift5_protos: 0x11c4
-  __TEXT.__swift5_proto: 0xa730
-  __TEXT.__swift5_types: 0x68bc
+  __TEXT.__swift5_proto: 0xa734
+  __TEXT.__swift5_types: 0x68b8
   __TEXT.__swift5_types2: 0xbc
-  __TEXT.__swift5_builtin: 0x27ec
-  __TEXT.__swift5_capture: 0x36b0
+  __TEXT.__swift5_builtin: 0x2788
+  __TEXT.__swift5_capture: 0x369c
   __TEXT.__objc_methtype: 0x2f6
   __TEXT.__swift5_mpenum: 0xe54
   __TEXT.__swift_as_entry: 0x1760
   __TEXT.__swift_as_ret: 0x1adc
   __TEXT.__swift_as_cont: 0x33e8
-  __TEXT.__oslogstring: 0x70c7
+  __TEXT.__oslogstring: 0x7267
   __TEXT.__swift5_entry: 0x8
   __TEXT.__constructor: 0x0
   __TEXT.__init_offsets: 0x0

   __TEXT.__term_offsets: 0x0
   __TEXT.__thread_starts: 0x0
   __TEXT.__chain_fixups: 0x148
-  __TEXT.__eh_frame: 0x78844
-  __DATA.__TIGHTBEAM_VT: 0x1080
-  __DATA.__TIGHTBEAM: 0x448
-  __DATA.__const: 0x11ebd8
-  __DATA.__data: 0x51f48
+  __TEXT.__eh_frame: 0x787e4
+  __DATA.__TIGHTBEAM_VT: 0x10b0
+  __DATA.__TIGHTBEAM: 0x450
+  __DATA.__const: 0x11ec10
+  __DATA.__data: 0x520b8
   __DATA.__mod_init_func: 0x48
   __DATA.__ENDPOINTS: 0x1bee5
   __DATA.__auth_ptr: 0x6410

   __DATA.__mod_term_func: 0x0
   __DATA.__thread_data: 0x0
   __DATA.__thread_bss: 0x30
-  __DATA.__bss: 0x248c0
+  __DATA.__bss: 0x247c0
   __DATA.__common: 0x3d79
   __PDATA.__auth_ptr: 0x280
   __PDATA.__const: 0x69a0

   __PDATA.__common: 0x2578
   __DATA_CONST.__mod_init_func: 0x0
   __DATA_CONST.__mod_term_func: 0x0
-  Functions: 50383
+  Functions: 50376
   Symbols:   1
-  CStrings:  15502
+  CStrings:  15532
 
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
+ "Wed Dec  9 20:27:31 PST 2026"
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
- "Sat Nov 14 19:03:34 PST 2026"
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
