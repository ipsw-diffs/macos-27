## ArchiveService

> `/System/Library/PrivateFrameworks/DesktopServicesPriv.framework/Versions/Current/XPCServices/ArchiveService.xpc/Contents/MacOS/ArchiveService`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`
- `__DATA.__thread_vars`
- `__DATA.__thread_data`

```diff

 1857.2.10.0.0
-  __TEXT.__text: 0x35474
-  __TEXT.__auth_stubs: 0x1bf0
+  __TEXT.__text: 0x355bc
+  __TEXT.__auth_stubs: 0x1c10
   __TEXT.__objc_stubs: 0x1f40
   __TEXT.__objc_methlist: 0x6dc
-  __TEXT.__gcc_except_tab: 0x4a8c
+  __TEXT.__gcc_except_tab: 0x4ab0
   __TEXT.__const: 0x99a
-  __TEXT.__cstring: 0x1e62
-  __TEXT.__oslogstring: 0x182b
+  __TEXT.__cstring: 0x1ec2
+  __TEXT.__oslogstring: 0x18a5
   __TEXT.__objc_methname: 0x25ac
   __TEXT.__objc_classname: 0xd2
   __TEXT.__objc_methtype: 0xc2f

   __TEXT.__unwind_info: 0x1568
   __TEXT.__eh_frame: 0xe0
   __DATA_CONST.__const: 0x15a8
-  __DATA_CONST.__cfstring: 0x1b00
+  __DATA_CONST.__cfstring: 0x1b20
   __DATA_CONST.__objc_classlist: 0x20
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x20

   __DATA_CONST.__objc_intobj: 0x60
   __DATA_CONST.__objc_arraydata: 0x1e8
   __DATA_CONST.__objc_arrayobj: 0x30
-  __DATA_CONST.__auth_got: 0xe08
+  __DATA_CONST.__auth_got: 0xe18
   __DATA_CONST.__got: 0x4b8
   __DATA_CONST.__auth_ptr: 0xf0
   __DATA.__objc_const: 0x7b0

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   Functions: 780
-  Symbols:   778
-  CStrings:  951
+  Symbols:   780
+  CStrings:  953
 
Symbols:
+ __qtn_file_init_with_path
+ _listxattr
Functions:
~ sub_10001fc04 : 444 -> 772
CStrings:
+ "Can't capture the item's quarantine record while archiving: an ACL denies reading its extended attributes"
+ "Refusing to archive %{public}@: its quarantine record can't be captured because an ACL denies reading extended attributes"
```
