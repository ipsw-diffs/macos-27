## AirPlay Receiver

> `/System/Library/CoreServices/AirPlay Receiver.app/Contents/MacOS/AirPlay Receiver`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__swift5_entry`
- `__TEXT.__swift5_typeref`
- `__TEXT.__swift5_builtin`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_types`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__swift5_protos`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__auth_ptr`

```diff

-1015.8.1.5.3
-  __TEXT.__text: 0x56064
-  __TEXT.__auth_stubs: 0x1770
-  __TEXT.__objc_stubs: 0x1e80
+1025.2.1.0.0
+  __TEXT.__text: 0x58988
+  __TEXT.__auth_stubs: 0x1800
+  __TEXT.__objc_stubs: 0x1ea0
   __TEXT.__objc_methlist: 0xefc
-  __TEXT.__const: 0x2f04
+  __TEXT.__const: 0x2f54
   __TEXT.__swift5_entry: 0x8
   __TEXT.__objc_classname: 0xc50
-  __TEXT.__objc_methname: 0x362d
-  __TEXT.__objc_methtype: 0xecb
-  __TEXT.__constg_swiftt: 0x1204
+  __TEXT.__objc_methname: 0x363d
+  __TEXT.__objc_methtype: 0xeeb
+  __TEXT.__constg_swiftt: 0x120c
   __TEXT.__swift5_typeref: 0x1c6e
-  __TEXT.__swift5_reflstr: 0xcbb
-  __TEXT.__swift5_fieldmd: 0xdb4
+  __TEXT.__swift5_reflstr: 0xcdb
+  __TEXT.__swift5_fieldmd: 0xdc0
   __TEXT.__swift5_builtin: 0xb4
   __TEXT.__swift5_assocty: 0x218
-  __TEXT.__oslogstring: 0x19fe
-  __TEXT.__swift5_capture: 0xac0
-  __TEXT.__cstring: 0x1a8d
+  __TEXT.__oslogstring: 0x1b4e
+  __TEXT.__swift5_capture: 0xb20
+  __TEXT.__cstring: 0x1bfd
   __TEXT.__swift5_proto: 0x134
   __TEXT.__swift5_types: 0x11c
   __TEXT.__swift_as_entry: 0xb0
-  __TEXT.__swift_as_ret: 0xac
-  __TEXT.__swift_as_cont: 0x164
+  __TEXT.__swift_as_ret: 0xa8
+  __TEXT.__swift_as_cont: 0x160
   __TEXT.__swift5_mpenum: 0x8
   __TEXT.__swift5_protos: 0x4
-  __TEXT.__unwind_info: 0x1978
-  __TEXT.__eh_frame: 0x2678
-  __DATA_CONST.__const: 0x2778
+  __TEXT.__unwind_info: 0x19e8
+  __TEXT.__eh_frame: 0x26f0
+  __DATA_CONST.__const: 0x2870
   __DATA_CONST.__objc_classlist: 0x140
   __DATA_CONST.__objc_protolist: 0x70
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x38
-  __DATA_CONST.__auth_got: 0xbc0
-  __DATA_CONST.__got: 0x4d0
+  __DATA_CONST.__auth_got: 0xc08
+  __DATA_CONST.__got: 0x4e8
   __DATA_CONST.__auth_ptr: 0x7c8
-  __DATA.__objc_const: 0x2688
-  __DATA.__objc_selrefs: 0xd80
-  __DATA.__objc_data: 0x1ab0
-  __DATA.__data: 0x1ed0
+  __DATA.__objc_const: 0x26a8
+  __DATA.__objc_selrefs: 0xd88
+  __DATA.__objc_data: 0x1ab8
+  __DATA.__data: 0x1ef8
   __DATA.__bss: 0x2720
-  __DATA.__common: 0x140
+  __DATA.__common: 0x148
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation
   - /System/Library/Frameworks/AVKit.framework/Versions/A/AVKit
+  - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/ActivityKit.framework/Versions/A/ActivityKit
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/ColorSync.framework/Versions/A/ColorSync

   - /System/Library/Frameworks/SwiftUI.framework/Versions/A/SwiftUI
   - /System/Library/PrivateFrameworks/AirPlayReceiverKit.framework/Versions/A/AirPlayReceiverKit
   - /System/Library/PrivateFrameworks/AirPlaySupport.framework/Versions/A/AirPlaySupport
+  - /System/Library/PrivateFrameworks/AppleAccount.framework/Versions/A/AppleAccount
   - /System/Library/PrivateFrameworks/FeatureFlags.framework/Versions/A/FeatureFlags
   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/swift/libswiftAVFoundation.dylib
   - /usr/lib/swift/libswiftAccelerate.dylib
+  - /usr/lib/swift/libswiftCompression.dylib
   - /usr/lib/swift/libswiftCore.dylib
   - /usr/lib/swift/libswiftCoreAudio.dylib
   - /usr/lib/swift/libswiftCoreFoundation.dylib

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 1669
-  Symbols:   762
-  CStrings:  983
+  Functions: 1702
+  Symbols:   775
+  CStrings:  1000
 
Symbols:
+ _CGDisplayIsBuiltin
+ _IONotificationPortCreate
+ _IONotificationPortDestroy
+ _IONotificationPortSetDispatchQueue
+ _IORegistryEntryCreateCFProperty
+ _IORegistryEntryFromPath
+ _IOServiceAddInterestNotification
+ _OBJC_CLASS_$_ACAccountStore
+ __swift_FORCE_LOAD_$_swiftCompression
+ _kCFAllocatorDefault
+ _kIOMainPortDefault
+ _swift_bridgeObjectRelease_n
+ _xpc_set_event_stream_handler
CStrings:
+ "%{public}s: reconciling server state"
+ "AirPlayReceiverScreenClamshellDidChange"
+ "AppleClamshellState"
+ "Clamshell observation failed: IONotificationPortCreate"
+ "Clamshell observation failed: IOPMrootDomain not found"
+ "Clamshell observation failed: IOServiceAddInterestNotification %{public}d"
+ "Clamshell observation start succeeded; isClosed=%{bool,public}d"
+ "Clamshell state change succeeded: isClosed -> %{bool,public}d"
+ "IOGeneralInterest"
+ "IOPower:/IOPowerConnection/IOPMrootDomain"
+ "No target screen; ending %ld session(s)"
+ "Receiver off (%{public}s): stopping server"
+ "Receiver off (%{public}s): terminating"
+ "Receiver off on launch (%{public}s): terminating"
+ "_hasPrimaryAppleAccount"
+ "aa_primaryAppleAccount"
+ "com.apple.accounts.changes"
+ "com.apple.notifyd.matching"
+ "didSelect: selected display no longer available; ignoring"
+ "disabled by security preferences"
+ "disabled in settings"
+ "no Apple Account in same-account mode"
+ "securityPrefsChanged"
+ "v16@?0@\"<OS_xpc_object>\"8"
- "Disabled by security preferences on launch: terminating"
- "Disabled by security preferences: terminating"
- "Receiver disabled by security preferences"
- "didSelect: selected display no longer connected; ignoring"
- "prefsChanged: reconciling server state"
- "screenChangeObserver"
- "securityPrefsChanged: reconciling server state"
```
