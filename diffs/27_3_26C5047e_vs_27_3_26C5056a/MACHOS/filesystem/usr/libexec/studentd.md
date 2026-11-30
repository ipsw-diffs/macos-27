## studentd

> `/usr/libexec/studentd`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_fieldmd`
- `__TEXT.__swift5_builtin`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_types`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_mpenum`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__auth_ptr`

```diff

-148.60.6.0.0
-  __TEXT.__text: 0xe65c4
-  __TEXT.__auth_stubs: 0x1f60
-  __TEXT.__objc_stubs: 0x13360
-  __TEXT.__objc_methlist: 0xb484
-  __TEXT.__objc_methname: 0x1a418
-  __TEXT.__objc_classname: 0x2cda
-  __TEXT.__objc_methtype: 0x41eb
-  __TEXT.__cstring: 0x6906
+148.61.1.0.0
+  __TEXT.__text: 0xe68dc
+  __TEXT.__auth_stubs: 0x1f70
+  __TEXT.__objc_stubs: 0x131e0
+  __TEXT.__objc_methlist: 0xb3fc
+  __TEXT.__objc_methname: 0x1a2a8
+  __TEXT.__objc_classname: 0x2cfa
+  __TEXT.__objc_methtype: 0x41cb
+  __TEXT.__cstring: 0x68f6
   __TEXT.__const: 0x1f38
-  __TEXT.__oslogstring: 0x7abe
+  __TEXT.__oslogstring: 0x7a7e
   __TEXT.__gcc_except_tab: 0x7c8
   __TEXT.__ustring: 0x818
-  __TEXT.__swift5_typeref: 0xf3a
-  __TEXT.__constg_swiftt: 0xa10
+  __TEXT.__swift5_typeref: 0xf98
+  __TEXT.__constg_swiftt: 0xa18
   __TEXT.__swift5_reflstr: 0x7e3
   __TEXT.__swift5_fieldmd: 0x6b8
   __TEXT.__swift5_builtin: 0x3c
   __TEXT.__swift5_assocty: 0x18
   __TEXT.__swift5_proto: 0xb8
   __TEXT.__swift5_types: 0x84
-  __TEXT.__swift5_capture: 0xbb8
-  __TEXT.__swift_as_entry: 0x1e8
-  __TEXT.__swift_as_ret: 0x27c
+  __TEXT.__swift5_capture: 0xbf4
+  __TEXT.__swift_as_entry: 0x1f0
+  __TEXT.__swift_as_ret: 0x288
   __TEXT.__swift_as_cont: 0x538
   __TEXT.__swift5_mpenum: 0x10
-  __TEXT.__unwind_info: 0x5d90
-  __TEXT.__eh_frame: 0x68c8
-  __DATA_CONST.__const: 0x5238
-  __DATA_CONST.__cfstring: 0x4960
-  __DATA_CONST.__objc_classlist: 0x950
+  __TEXT.__unwind_info: 0x5918
+  __TEXT.__eh_frame: 0x6a10
+  __DATA_CONST.__const: 0x5300
+  __DATA_CONST.__cfstring: 0x4940
+  __DATA_CONST.__objc_classlist: 0x958
   __DATA_CONST.__objc_catlist: 0x80
   __DATA_CONST.__objc_protolist: 0x2e8
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x58
-  __DATA_CONST.__objc_superrefs: 0x8a8
+  __DATA_CONST.__objc_superrefs: 0x8b0
   __DATA_CONST.__objc_arraydata: 0x960
   __DATA_CONST.__objc_dictobj: 0x1770
   __DATA_CONST.__objc_intobj: 0xf0
   __DATA_CONST.__objc_doubleobj: 0x50
-  __DATA_CONST.__auth_got: 0xfc0
-  __DATA_CONST.__got: 0x14b8
+  __DATA_CONST.__auth_got: 0xfc8
+  __DATA_CONST.__got: 0x14b0
   __DATA_CONST.__auth_ptr: 0x348
-  __DATA.__objc_const: 0x16198
-  __DATA.__objc_selrefs: 0x55e8
-  __DATA.__objc_ivar: 0xa1c
-  __DATA.__objc_data: 0x6368
-  __DATA.__data: 0x2f40
-  __DATA.__bss: 0x1e90
+  __DATA.__objc_const: 0x161f0
+  __DATA.__objc_selrefs: 0x5580
+  __DATA.__objc_ivar: 0xa14
+  __DATA.__objc_data: 0x63c0
+  __DATA.__data: 0x2f48
+  __DATA.__bss: 0x1eb0
   __DATA.__common: 0x78
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation
   - /System/Library/Frameworks/AVRouting.framework/Versions/A/AVRouting

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 5629
+  Functions: 5631
   Symbols:   1280
-  CStrings:  5975
+  CStrings:  5960
 
Symbols:
+ _$sSa11descriptionSSvg
+ _CRKDeviceAppLockedApplicationsKey
- _OBJC_CLASS_$_DMFOpenAppRequest
- _OBJC_CLASS_$_DMFStartAppLockRequest
CStrings:
+ "-[STUStartAppLockOperation performRequest:]"
+ "Adding Guided Browser to the existing app lock: %{public}s"
+ "B40@0:8@16^@24@?32"
+ "BundleIdentifiers"
+ "STUAppLockedApplicationsPropertyProvider"
+ "STUAppLockedApplicationsPropertyProvider.m"
+ "T@\"NSArray\",C,N"
+ "addsToExistingAppLock"
+ "appLockedApplications"
+ "appLockedApplications = %{public}@"
+ "setAddsToExistingAppLock:"
+ "setAppLockedApplications:"
+ "transferLockWithRequest:error:completion:"
- "%{public}@: App Locked: %{public}@. Open Apps: %{public}@"
- "%{public}@: Device already locked to %{public}@ nothing to do"
- "+[STUOpenAppOperation crkOpenAppRequestFromRequest:]"
- "@\"CRKOpenAppRequest\""
- "B48@0:8@16@24^@32@?40"
- "Device is already app locked to %{public}s"
- "STUStartAppLockOperationContext"
- "T@\"CRKOpenAppRequest\",&,N,V_backingOpenAppRequest"
- "_backingOpenAppRequest"
- "appLockOperationFailed:"
- "backingOpenAppRequest"
- "beginObservingDevice"
- "bundleIdentifierForRequest:"
- "bundleIdentifiersForRequest:"
- "crkOpenAppRequestFromDMFRequest:"
- "crkOpenAppRequestFromRequest:"
- "endObservingDevice"
- "isDMFRequest"
- "isDMFRequest:"
- "isTargetBundleIdentifierOpen"
- "isValidRequestClass:"
- "mIsObservingDevice"
- "primaryBundleIdentifier"
- "primaryBundleIdentifierForRequest:"
- "setBackingOpenAppRequest:"
- "setLockInApp:"
- "trackLongRunningOperation:"
- "transferLockToBundleIdentifiers:primaryBundleIdentifier:error:completion:"
```
