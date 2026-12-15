## powerd

> `/System/Library/CoreServices/powerd.bundle/powerd`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_data`

```diff

-2043.60.10.0.1
-  __TEXT.__text: 0x6d9c0
+2043.80.8.0.0
+  __TEXT.__text: 0x6dab0
   __TEXT.__auth_stubs: 0x1dd0
-  __TEXT.__objc_stubs: 0x4560
-  __TEXT.__objc_methlist: 0x1e3c
+  __TEXT.__objc_stubs: 0x4580
+  __TEXT.__objc_methlist: 0x1e7c
   __TEXT.__const: 0x340
-  __TEXT.__cstring: 0x7b39
-  __TEXT.__objc_methname: 0x5de9
-  __TEXT.__oslogstring: 0xbfdc
+  __TEXT.__cstring: 0x7c19
+  __TEXT.__objc_methname: 0x5ec0
+  __TEXT.__oslogstring: 0xc015
   __TEXT.__objc_classname: 0x2a8
   __TEXT.__objc_methtype: 0x7b5
   __TEXT.__gcc_except_tab: 0x3e4
   __TEXT.__dlopen_cstrs: 0x152
-  __TEXT.__unwind_info: 0x2018
-  __DATA_CONST.__const: 0x2590
-  __DATA_CONST.__cfstring: 0x6c20
+  __TEXT.__unwind_info: 0x2020
+  __DATA_CONST.__const: 0x2640
+  __DATA_CONST.__cfstring: 0x6d80
   __DATA_CONST.__objc_classlist: 0xb0
   __DATA_CONST.__objc_protolist: 0x38
   __DATA_CONST.__objc_imageinfo: 0x8

   __DATA_CONST.__auth_got: 0xef8
   __DATA_CONST.__got: 0x390
   __DATA_CONST.__auth_ptr: 0x18
-  __DATA.__objc_const: 0x36e0
-  __DATA.__objc_selrefs: 0x1710
-  __DATA.__objc_ivar: 0x2c4
+  __DATA.__objc_const: 0x3710
+  __DATA.__objc_selrefs: 0x1738
+  __DATA.__objc_ivar: 0x2c8
   __DATA.__objc_data: 0x6e0
-  __DATA.__data: 0x8fc
-  __DATA.__bss: 0xf30
+  __DATA.__data: 0x8f8
+  __DATA.__bss: 0xf38
   __DATA.__common: 0x1270
   __CGPreLoginApp.__cgpreloginapp: 0x0
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libspindump.dylib
   - /usr/lib/libsystemstats.dylib
-  Functions: 2354
+  Functions: 2359
   Symbols:   598
-  CStrings:  3727
+  CStrings:  3744
 
Symbols:
+ _MKBGetDeviceLockState
- _strnstr
CStrings:
+ "Migrated renamed health data key (renamedKey=%{public}@)"
+ "NCCp"
+ "NCCp Epoch Timestamp"
+ "NCCp FCC Average History Count"
+ "NCCp FCC Day Sample Average"
+ "NCCp FCC Day Sample Count"
+ "NCCp Last Update Cycle Count"
+ "NCCp NCC Input"
+ "NCCp Previous Epoch Timestamp"
+ "NCCp Raw Average Capacity"
+ "NCCp Seed"
+ "NCCp Seed Timestamp"
+ "TB,V_activity_level_trigger_enabled"
+ "_activity_level_trigger_enabled"
+ "activityInterruptionDebounceSeconds"
+ "activity_level_trigger_enabled"
+ "isActivityLevelTriggerEnabled"
+ "isKeybagLocked"
+ "setActivity_level_trigger_enabled:"
- "boot-args"
- "debug="
```
