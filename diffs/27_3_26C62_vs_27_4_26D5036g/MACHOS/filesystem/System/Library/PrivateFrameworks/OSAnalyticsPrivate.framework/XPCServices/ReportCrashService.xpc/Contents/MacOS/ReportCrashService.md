## ReportCrashService

> `/System/Library/PrivateFrameworks/OSAnalyticsPrivate.framework/XPCServices/ReportCrashService.xpc/Contents/MacOS/ReportCrashService`

### Sections with Same Size but Changed Content

- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_types`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_data`

```diff

-1056.61.2.0.0
-  __TEXT.__text: 0x55c70
+1056.80.4.0.0
+  __TEXT.__text: 0x56ba0
   __TEXT.__auth_stubs: 0x2540
-  __TEXT.__objc_stubs: 0x42a0
-  __TEXT.__objc_methlist: 0x1164
-  __TEXT.__const: 0x12e0
-  __TEXT.__objc_methname: 0x4d5a
-  __TEXT.__oslogstring: 0x386e
-  __TEXT.__cstring: 0x5b25
+  __TEXT.__objc_stubs: 0x4360
+  __TEXT.__objc_methlist: 0x1194
+  __TEXT.__const: 0x1300
+  __TEXT.__objc_methname: 0x4e7a
+  __TEXT.__oslogstring: 0x39be
+  __TEXT.__cstring: 0x5b45
   __TEXT.__objc_classname: 0x4e1
-  __TEXT.__objc_methtype: 0xca1
+  __TEXT.__objc_methtype: 0xcb1
   __TEXT.__gcc_except_tab: 0x4f4
   __TEXT.__dlopen_cstrs: 0xf5
   __TEXT.__swift5_typeref: 0x75e
   __TEXT.__swift5_capture: 0x2a4
   __TEXT.__constg_swiftt: 0x4e8
   __TEXT.__swift5_builtin: 0x3c
-  __TEXT.__swift5_reflstr: 0x597
-  __TEXT.__swift5_fieldmd: 0x840
+  __TEXT.__swift5_reflstr: 0x5f7
+  __TEXT.__swift5_fieldmd: 0x864
   __TEXT.__swift5_assocty: 0x48
   __TEXT.__swift5_proto: 0x9c
   __TEXT.__swift5_types: 0x64
   __TEXT.__swift_as_entry: 0x1c
   __TEXT.__swift_as_ret: 0x24
   __TEXT.__swift_as_cont: 0x40
-  __TEXT.__unwind_info: 0x10f8
-  __TEXT.__eh_frame: 0xa28
-  __DATA_CONST.__const: 0x1ba0
-  __DATA_CONST.__cfstring: 0x78e0
+  __TEXT.__unwind_info: 0x1110
+  __TEXT.__eh_frame: 0xa38
+  __DATA_CONST.__const: 0x1bb0
+  __DATA_CONST.__cfstring: 0x7900
   __DATA_CONST.__objc_classlist: 0x98
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x38

   __DATA_CONST.__auth_got: 0x12b0
   __DATA_CONST.__got: 0x650
   __DATA_CONST.__auth_ptr: 0x368
-  __DATA.__objc_const: 0x2f10
-  __DATA.__objc_selrefs: 0x12c0
-  __DATA.__objc_ivar: 0x2bc
+  __DATA.__objc_const: 0x2f70
+  __DATA.__objc_selrefs: 0x12f0
+  __DATA.__objc_ivar: 0x2c4
   __DATA.__objc_data: 0x9a8
-  __DATA.__data: 0xcd8
+  __DATA.__data: 0xcf8
   __DATA.__crash_info: 0x148
   __DATA.__bss: 0x1550
   __DATA.__common: 0x28

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 1193
+  Functions: 1198
   Symbols:   618
-  CStrings:  2400
+  CStrings:  2417
 
CStrings:
+ " Containing app: %{public}s"
+ "@32@0:8@16^@24"
+ "T@\"NSString\",R,N,V_containingAppBundleID"
+ "T@\"NSString\",R,N,V_containingAppTeamID"
+ "[*] Ignoring containing app %{public}s: team '%{public}s' != crashing process team '%{public}s'"
+ "[*] Not invoking extensions: the process that crashed is crash reporter extension %{public}s"
+ "_containingAppBundleID"
+ "_containingAppTeamID"
+ "app extension %{public}@ is contained by app %{public}@"
+ "bundleIdentifier"
+ "containingAppBundleID"
+ "containingAppTeamID"
+ "containingBundleRecordForAppExtensionBundleURL:error:"
+ "loadContainingAppInfo"
+ "no containing app for app extension %{public}@: %{public}@"
+ "not registered with LaunchServices"
+ "teamIdentifier"
```
