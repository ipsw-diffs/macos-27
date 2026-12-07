## linkd

> `/usr/libexec/linkd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__swift5_entry`
- `__TEXT.__swift5_builtin`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift_as_ret`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`

```diff

 301.2.12.2.0
-  __TEXT.__text: 0xba854
-  __TEXT.__auth_stubs: 0x2600
+  __TEXT.__text: 0xbd9b8
+  __TEXT.__auth_stubs: 0x2620
   __TEXT.__objc_stubs: 0x2760
   __TEXT.__objc_methlist: 0xe74
   __TEXT.__swift5_entry: 0x8
-  __TEXT.__const: 0x5622
-  __TEXT.__objc_classname: 0x8e6
-  __TEXT.__objc_methname: 0x3fcd
+  __TEXT.__const: 0x5722
+  __TEXT.__objc_classname: 0x916
+  __TEXT.__objc_methname: 0x401d
   __TEXT.__objc_methtype: 0x195d
-  __TEXT.__constg_swiftt: 0x1cbc
-  __TEXT.__swift5_typeref: 0x2c7c
-  __TEXT.__swift5_reflstr: 0x1297
-  __TEXT.__swift5_fieldmd: 0x1650
+  __TEXT.__constg_swiftt: 0x1d24
+  __TEXT.__swift5_typeref: 0x2ccc
+  __TEXT.__swift5_reflstr: 0x1337
+  __TEXT.__swift5_fieldmd: 0x16d0
   __TEXT.__swift5_builtin: 0x1cc
   __TEXT.__swift5_assocty: 0x2d0
-  __TEXT.__swift5_proto: 0x2d0
-  __TEXT.__swift5_types: 0x1b4
+  __TEXT.__swift5_proto: 0x2d4
+  __TEXT.__swift5_types: 0x1bc
   __TEXT.__swift5_mpenum: 0x18
-  __TEXT.__cstring: 0x1e1b
-  __TEXT.__swift5_capture: 0x2d94
-  __TEXT.__oslogstring: 0x5094
+  __TEXT.__cstring: 0x1e9b
+  __TEXT.__swift5_capture: 0x2e14
+  __TEXT.__oslogstring: 0x5244
   __TEXT.__swift5_protos: 0x68
   __TEXT.__swift_as_entry: 0x598
   __TEXT.__swift_as_cont: 0x724
   __TEXT.__swift_as_ret: 0x568
-  __TEXT.__unwind_info: 0x4198
-  __TEXT.__eh_frame: 0x9e38
-  __DATA_CONST.__const: 0x92d0
-  __DATA_CONST.__objc_classlist: 0xe8
+  __TEXT.__unwind_info: 0x4240
+  __TEXT.__eh_frame: 0x9eb0
+  __DATA_CONST.__const: 0x94f8
+  __DATA_CONST.__objc_classlist: 0xf0
   __DATA_CONST.__objc_protolist: 0x180
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0xc0
-  __DATA_CONST.__auth_got: 0x1308
-  __DATA_CONST.__got: 0xa30
-  __DATA_CONST.__auth_ptr: 0x12e0
-  __DATA.__objc_const: 0x22d8
+  __DATA_CONST.__auth_got: 0x1318
+  __DATA_CONST.__got: 0xa40
+  __DATA_CONST.__auth_ptr: 0x1310
+  __DATA.__objc_const: 0x2430
   __DATA.__objc_selrefs: 0xe30
   __DATA.__objc_data: 0xa48
-  __DATA.__data: 0x3978
+  __DATA.__data: 0x3ac8
   __DATA.__bss: 0x3f80
-  __DATA.__common: 0x308
+  __DATA.__common: 0x320
   - /System/Library/Frameworks/AppIntents.framework/Versions/A/AppIntents
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreLocation.framework/Versions/A/CoreLocation

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 5313
-  Symbols:   1106
-  CStrings:  1230
+  Functions: 5378
+  Symbols:   1109
+  CStrings:  1245
 
Symbols:
+ _$s10Foundation10CocoaErrorV4CodeV14fileNoSuchFileAEvgZ
+ _$s10Foundation10CocoaErrorV4CodeVSQAAMc
+ _$sSy10FoundationE8containsySbqd__SyRd__lF
CStrings:
+ "ExtensionEntitlementAudit: %{public}s (pid %{public}d) lacks both %{public}s and %{public}s, REJECTED"
+ "Failed to remove stream %{public}s: %@"
+ "Keeping transcript for %{public}s: bundle is back"
+ "No stream to remove for %{public}s"
+ "Refusing to remove stream with identifier: %{public}s"
+ "Removed stream %{public}s"
+ "Removed transcript for uninstalled bundle: %{public}s"
+ "_TtC10LinkDaemon29TranscriptCoordinatorObserver"
+ "com.apple.linkd.transcript.cleanup"
+ "com.apple.private.appintents.connection"
+ "deleteUninstalledBundleRecords"
+ "isBundleInstalled"
+ "removeDownstreamRecords"
+ "schedule"
+ "transcriptObservers"
```
