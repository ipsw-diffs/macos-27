## MediaPlayer

> `/System/iOSSupport/System/Library/Frameworks/MediaPlayer.framework/Versions/A/MediaPlayer`

```diff

-4026.300.20.0.0
-  __TEXT.__text: 0x20e970
-  __TEXT.__objc_methlist: 0x2180c
-  __TEXT.__const: 0x4da0
-  __TEXT.__cstring: 0x29ea5
-  __TEXT.__oslogstring: 0x10070
+4026.400.9.0.0
+  __TEXT.__text: 0x20e628
+  __TEXT.__objc_methlist: 0x217ec
+  __TEXT.__const: 0x4d90
+  __TEXT.__cstring: 0x29e25
+  __TEXT.__oslogstring: 0xff80
   __TEXT.__gcc_except_tab: 0xa4c8
   __TEXT.__dlopen_cstrs: 0x25c
   __TEXT.__ustring: 0x1dc

   __TEXT.__swift5_mpenum: 0x8
   __TEXT.__swift5_protos: 0x4
   __TEXT.__swift5_types2: 0x4
-  __TEXT.__unwind_info: 0xc240
+  __TEXT.__unwind_info: 0xc230
   __TEXT.__eh_frame: 0x4a8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __DATA_CONST.__objc_protolist: 0x368
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x10
-  __DATA_CONST.__objc_selrefs: 0x103f0
+  __DATA_CONST.__objc_selrefs: 0x103d0
   __DATA_CONST.__objc_protorefs: 0xa8
   __DATA_CONST.__objc_superrefs: 0xbb0
   __DATA_CONST.__objc_arraydata: 0x830
-  __DATA_CONST.__got: 0x1ef0
-  __AUTH_CONST.__const: 0x4c00
-  __AUTH_CONST.__cfstring: 0x20780
+  __DATA_CONST.__got: 0x1ed8
+  __AUTH_CONST.__const: 0x4be0
+  __AUTH_CONST.__cfstring: 0x206e0
   __AUTH_CONST.__objc_const: 0x382c0
   __AUTH_CONST.__weak_auth_got: 0x10
   __AUTH_CONST.__objc_intobj: 0x348
   __AUTH_CONST.__objc_arrayobj: 0xeb8
   __AUTH_CONST.__objc_doubleobj: 0x40
-  __AUTH_CONST.__auth_got: 0x1c88
+  __AUTH_CONST.__auth_got: 0x1c78
   __AUTH.__objc_data: 0x6ff0
   __AUTH.__data: 0x100
   __DATA.__objc_ivar: 0x2228
   __DATA.__data: 0x2c30
-  __DATA.__bss: 0x1c00
+  __DATA.__bss: 0x1bf0
   __DATA.__common: 0x18
   __DATA_DIRTY.__objc_data: 0x3b10
   __DATA_DIRTY.__data: 0x100

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 13719
-  Symbols:   29786
-  CStrings:  5972
+  Functions: 13714
+  Symbols:   29772
+  CStrings:  5963
 
Symbols:
- +[MPHomeUserMonitor fallbackIsExplicitAllowed]
- -[MPHomeUserMonitor _handleHomeMemberRestrictionsDidChangeNotification:]
- _ICUserProfileStoreHomeMemberRestrictionsDidChangeNotification
- _OBJC_CLASS_$_ICUserProfileStore
- _SANDBOX_CHECK_NO_REPORT
- ___46+[MPHomeUserMonitor fallbackIsExplicitAllowed]_block_invoke
- ___72-[MPHomeUserMonitor _handleHomeMemberRestrictionsDidChangeNotification:]_block_invoke
- _fallbackIsExplicitAllowed.homeDefaults
- _fallbackIsExplicitAllowed.onceToken
- _getpid
- _objc_msgSend$allowsExplicitContentForHomeMemberIdentifier:
- _objc_msgSend$fallbackIsExplicitAllowed
- _objc_msgSend$sharedStore
- _sandbox_check
CStrings:
+ "<MPHomeUserMonitor %p> _loadAllowExplicitValueFromSetting: userID=%{private}@ cachedValue=%{BOOL}u newValue=%{BOOL}u"
- "<MPHomeUserMonitor %p> ICUserProfileStore home member restrictions did change"
- "<MPHomeUserMonitor %p> _loadAllowExplicitValueFromSetting: userID=%{private}@ source=%{public}@ cachedValue=%{BOOL}u newValue=%{BOOL}u"
- "Fallback"
- "GuestExplicitContentIsAllowed"
- "HomeKit"
- "MPHomeUserMonitor.fallbackIsExplicitAllowed: cannot read com.apple.home, using MPHomeUserPreferenceAllowExplicitFallbackValue=%{BOOL}u"
- "UserProfileExplicitAllowed"
- "UserProfiles"
- "com.apple.home"
- "user-preference-read"
```
