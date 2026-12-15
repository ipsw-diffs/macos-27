## backupd

> `/System/Library/CoreServices/TimeMachine/backupd`

### Sections with Same Size but Changed Content

- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_fieldmd`
- `__TEXT.__swift5_builtin`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_types`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__swift5_entry`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__auth_ptr`

```diff

-2616.3.1.0.0
-  __TEXT.__text: 0x14a264
-  __TEXT.__auth_stubs: 0x4030
-  __TEXT.__objc_stubs: 0x8ae0
-  __TEXT.__objc_methlist: 0x3140
-  __TEXT.__const: 0x8b30
+2616.3.3.0.0
+  __TEXT.__text: 0x14c660
+  __TEXT.__auth_stubs: 0x4040
+  __TEXT.__objc_stubs: 0x8bc0
+  __TEXT.__objc_methlist: 0x3188
+  __TEXT.__const: 0x8ba0
   __TEXT.__gcc_except_tab: 0xc10
-  __TEXT.__cstring: 0x12729
-  __TEXT.__objc_methname: 0xb065
+  __TEXT.__cstring: 0x128d9
+  __TEXT.__objc_methname: 0xb1f5
   __TEXT.__objc_classname: 0x103c
-  __TEXT.__objc_methtype: 0x2d6b
-  __TEXT.__swift5_typeref: 0x369b
-  __TEXT.__constg_swiftt: 0x2ba0
+  __TEXT.__objc_methtype: 0x2d8b
+  __TEXT.__swift5_typeref: 0x36bd
+  __TEXT.__constg_swiftt: 0x2ba8
   __TEXT.__swift5_reflstr: 0x2853
   __TEXT.__swift5_fieldmd: 0x2a8c
-  __TEXT.__swift5_capture: 0x273c
+  __TEXT.__swift5_capture: 0x27f4
   __TEXT.__swift5_builtin: 0x26c
   __TEXT.__swift5_assocty: 0x968
   __TEXT.__swift5_protos: 0x50
   __TEXT.__swift5_proto: 0x740
   __TEXT.__swift5_types: 0x3b4
-  __TEXT.__swift_as_entry: 0x354
-  __TEXT.__swift_as_ret: 0x30c
-  __TEXT.__swift_as_cont: 0x514
+  __TEXT.__swift_as_entry: 0x36c
+  __TEXT.__swift_as_ret: 0x31c
+  __TEXT.__swift_as_cont: 0x534
   __TEXT.__swift5_mpenum: 0x10
   __TEXT.__swift5_entry: 0x8
-  __TEXT.__unwind_info: 0x57d0
-  __TEXT.__eh_frame: 0xa808
-  __DATA_CONST.__const: 0x8b50
-  __DATA_CONST.__cfstring: 0x57c0
+  __TEXT.__unwind_info: 0x5888
+  __TEXT.__eh_frame: 0xaaf8
+  __DATA_CONST.__const: 0x8c90
+  __DATA_CONST.__cfstring: 0x5820
   __DATA_CONST.__objc_classlist: 0x280
   __DATA_CONST.__objc_catlist: 0x80
   __DATA_CONST.__objc_protolist: 0x2c0

   __DATA_CONST.__objc_intobj: 0x60
   __DATA_CONST.__objc_arraydata: 0xe8
   __DATA_CONST.__objc_arrayobj: 0x150
-  __DATA_CONST.__auth_got: 0x2030
-  __DATA_CONST.__got: 0xee0
+  __DATA_CONST.__auth_got: 0x2038
+  __DATA_CONST.__got: 0xee8
   __DATA_CONST.__auth_ptr: 0xa78
-  __DATA.__objc_const: 0x7a40
-  __DATA.__objc_selrefs: 0x2750
+  __DATA.__objc_const: 0x7a50
+  __DATA.__objc_selrefs: 0x2798
   __DATA.__objc_ivar: 0x2c4
-  __DATA.__objc_data: 0x2940
-  __DATA.__data: 0x4c48
+  __DATA.__objc_data: 0x2948
+  __DATA.__data: 0x4c68
   __DATA.__bss: 0xa778
   __DATA.__common: 0x128
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit

   - /usr/lib/swift/libswift_DarwinFoundation1.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 5328
-  Symbols:   1726
-  CStrings:  3738
+  Functions: 5359
+  Symbols:   1728
+  CStrings:  3760
 
Symbols:
+ _OBJC_CLASS_$_TMContainedDirectory
+ _fstat
+ _openat
+ _strchr
+ _unlinkat
- _xpc_array_create
- _xpc_array_set_string
- _xpc_dictionary_set_value
CStrings:
+ "' - it changed since it was enumerated"
+ "' for volume store directory: "
+ "."
+ ".."
+ "Existing mount discovered at local snapshot directory %@, not cleaning it up!"
+ "Failed to remove "
+ "Refusing to unlink '"
+ "Sanitised volume name '"
+ "Unable to open %@ for cleanup, error: %d"
+ "Unable to stat %@ for cleanup, error: %d"
+ "Unexpected ownership (uid: %d, gid: %d, mode: %o) on %@, not cleaning it up!"
+ "_basePathIsSafeForCleanup"
+ "_openBasePathForCleanup:"
+ "clear()"
+ "createDirectoryAtRelativePath:mode:error:"
+ "fileHandleForItemAtRelativePath:flags:mode:error:"
+ "i24@0:8^i16"
+ "initWithURL:symlinkPolicy:error:"
+ "isEqualToArray:"
+ "mountLocalSnapshotMountPoints(for:onVolume:)"
+ "mountLocalSnapshotMountPointsForDate:onVolume:reply:"
+ "openEnumeratedItem(path:info:)"
+ "removeItemAtRelativePath:error:"
+ "tm_volumeStoreDirectoryName"
+ "unmountLocalSnapshotMountPoints(for:onVolume:)"
+ "unmountLocalSnapshotMountPointsForDate:onVolume:reply:"
+ "v40@0:8@\"NSDate\"16@\"NSString\"24@?<v@?@\"NSArray\"@\"NSError\">32"
- "%@ message does not specify date nor disk!"
- "TM_MSG_MOUNT_LOCAL_SNAPSHOTS"
- "TM_MSG_UNMOUNT_LOCAL_SNAPSHOTS"
- "fileHandleForWritingToURL:error:"
- "mountpoints"
```
