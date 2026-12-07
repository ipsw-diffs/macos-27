## AirPlay Receiver

> `/System/Library/CoreServices/AirPlay Receiver.app/Contents/MacOS/AirPlay Receiver`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__swift5_entry`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_fieldmd`
- `__TEXT.__swift5_builtin`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_types`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__swift5_protos`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA.__objc_const`
- `__DATA.__objc_data`

```diff

 1015.8.1.5.3
-  __TEXT.__text: 0x51e38
-  __TEXT.__auth_stubs: 0x1710
-  __TEXT.__objc_stubs: 0x1de0
+  __TEXT.__text: 0x56064
+  __TEXT.__auth_stubs: 0x1770
+  __TEXT.__objc_stubs: 0x1e80
   __TEXT.__objc_methlist: 0xefc
-  __TEXT.__const: 0x2de4
+  __TEXT.__const: 0x2f04
   __TEXT.__swift5_entry: 0x8
   __TEXT.__objc_classname: 0xc50
-  __TEXT.__objc_methname: 0x357d
-  __TEXT.__objc_methtype: 0xedb
+  __TEXT.__objc_methname: 0x362d
+  __TEXT.__objc_methtype: 0xecb
   __TEXT.__constg_swiftt: 0x1204
-  __TEXT.__swift5_typeref: 0x1c62
+  __TEXT.__swift5_typeref: 0x1c6e
   __TEXT.__swift5_reflstr: 0xcbb
   __TEXT.__swift5_fieldmd: 0xdb4
   __TEXT.__swift5_builtin: 0xb4
   __TEXT.__swift5_assocty: 0x218
-  __TEXT.__oslogstring: 0x16ce
-  __TEXT.__cstring: 0x18fd
-  __TEXT.__swift5_capture: 0xa30
+  __TEXT.__oslogstring: 0x19fe
+  __TEXT.__swift5_capture: 0xac0
+  __TEXT.__cstring: 0x1a8d
   __TEXT.__swift5_proto: 0x134
   __TEXT.__swift5_types: 0x11c
+  __TEXT.__swift_as_entry: 0xb0
+  __TEXT.__swift_as_ret: 0xac
+  __TEXT.__swift_as_cont: 0x164
   __TEXT.__swift5_mpenum: 0x8
-  __TEXT.__swift_as_entry: 0x98
-  __TEXT.__swift_as_ret: 0x90
-  __TEXT.__swift_as_cont: 0x130
   __TEXT.__swift5_protos: 0x4
-  __TEXT.__unwind_info: 0x1860
-  __TEXT.__eh_frame: 0x2248
-  __DATA_CONST.__const: 0x2598
+  __TEXT.__unwind_info: 0x1978
+  __TEXT.__eh_frame: 0x2678
+  __DATA_CONST.__const: 0x2778
   __DATA_CONST.__objc_classlist: 0x140
   __DATA_CONST.__objc_protolist: 0x70
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x38
-  __DATA_CONST.__auth_got: 0xb90
-  __DATA_CONST.__got: 0x4c8
-  __DATA_CONST.__auth_ptr: 0x7a8
+  __DATA_CONST.__auth_got: 0xbc0
+  __DATA_CONST.__got: 0x4d0
+  __DATA_CONST.__auth_ptr: 0x7c8
   __DATA.__objc_const: 0x2688
-  __DATA.__objc_selrefs: 0xd58
+  __DATA.__objc_selrefs: 0xd80
   __DATA.__objc_data: 0x1ab0
-  __DATA.__data: 0x1e60
-  __DATA.__bss: 0x2700
-  __DATA.__common: 0x138
+  __DATA.__data: 0x1ed0
+  __DATA.__bss: 0x2720
+  __DATA.__common: 0x140
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation
   - /System/Library/Frameworks/AVKit.framework/Versions/A/AVKit
   - /System/Library/Frameworks/ActivityKit.framework/Versions/A/ActivityKit

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 1597
-  Symbols:   756
-  CStrings:  954
+  Functions: 1669
+  Symbols:   762
+  CStrings:  983
 
Symbols:
+ _$s10Foundation22_convertNSErrorToErrorys0E0_pSo0C0CSgF
+ _APSSettingsGetIntWithDefault
+ _IOPMAssertionCreateWithName
+ _IOPMAssertionDeclareUserActivity
+ __os_feature_enabled_impl
+ _swift_willThrow
CStrings:
+ "Advertising access mode set to %lu"
+ "AirPlay"
+ "AirPlay Receiver enable prompt closed while enabled succeeded: reverting to background"
+ "AirPlay Receiver enabled while prompt open succeeded: showing on confirmation"
+ "AirPlayReceiverAdvertisingAccessMode"
+ "AirPlayReceiverEnabled"
+ "AirPlayReceiverMacApp"
+ "AirPlay_Receiver/AirPlayReceiverPreferencesObserver.swift"
+ "Disabled by security preferences: terminating"
+ "PreventUserIdleDisplaySleep"
+ "Quit requested, stopping sessions and reverting to background"
+ "Receiver disabled by security preferences"
+ "Receiver server started: sessions=%ld, display=%ldx%ld, hdr=%lu, modes=%lu"
+ "Receiver server stop succeeded"
+ "Stopping receiver server"
+ "assertion failed for PreventUserIdleDisplaySleep with error %{public}d"
+ "com.apple.CPProfilePreferencesChanged"
+ "com.apple.airplay.receiver.prefs"
+ "denyInterruptions"
+ "kDictationIMNotificationUseOnlyOfflineDictationChanged"
+ "prefsChanged: reconciling server state"
+ "securityPrefsChanged: reconciling server state"
+ "setAdvertisingAccessMode:withError:"
+ "setDisplayHDRMode:"
+ "setMaxNumberOfConcurrentSessions:"
+ "setting advertising mode to %lu failed: %s"
+ "startReceiverServerWithSupportedRenderingModes:"
+ "stopReceiverServer"
+ "user activity assertion failed with error %{public}d"
```
