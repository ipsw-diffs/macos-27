## mdsync

> `/System/Library/Frameworks/CoreServices.framework/Versions/Current/Frameworks/Metadata.framework/Versions/Current/Support/mdsync`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__objc_methlist`
- `__TEXT.__dof_MetadataI`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 2465.2.13.400.0
-  __TEXT.__text: 0x5306c
-  __TEXT.__auth_stubs: 0x2d10
-  __TEXT.__objc_stubs: 0x2500
+  __TEXT.__text: 0x53674
+  __TEXT.__auth_stubs: 0x2d00
+  __TEXT.__objc_stubs: 0x2520
   __TEXT.__init_offsets: 0x4
   __TEXT.__objc_methlist: 0xa44
   __TEXT.__const: 0x2104
-  __TEXT.__cstring: 0x9c95
-  __TEXT.__objc_methname: 0x2649
+  __TEXT.__cstring: 0x9cec
+  __TEXT.__objc_methname: 0x26b4
   __TEXT.__objc_classname: 0x1ea
-  __TEXT.__objc_methtype: 0xbc8
-  __TEXT.__gcc_except_tab: 0x82c
-  __TEXT.__oslogstring: 0x2f0c
+  __TEXT.__objc_methtype: 0xbd7
+  __TEXT.__gcc_except_tab: 0x834
+  __TEXT.__oslogstring: 0x2f9f
   __TEXT.__ustring: 0x86
   __TEXT.__dof_MetadataI: 0x1e9
-  __TEXT.__unwind_info: 0x16c8
-  __DATA_CONST.__const: 0x5118
+  __TEXT.__unwind_info: 0x16d8
+  __DATA_CONST.__const: 0x5158
   __DATA_CONST.__cfstring: 0x4760
   __DATA_CONST.__objc_classlist: 0xb8
   __DATA_CONST.__objc_catlist: 0x10

   __DATA_CONST.__objc_arraydata: 0x78
   __DATA_CONST.__objc_dictobj: 0x50
   __DATA_CONST.__objc_arrayobj: 0x18
-  __DATA_CONST.__auth_got: 0x1698
+  __DATA_CONST.__auth_got: 0x1690
   __DATA_CONST.__got: 0x568
   __DATA_CONST.__auth_ptr: 0xd8
   __DATA.__objc_const: 0x22f8
-  __DATA.__objc_selrefs: 0xb18
+  __DATA.__objc_selrefs: 0xb20
   __DATA.__objc_ivar: 0x1f0
   __DATA.__objc_data: 0x730
   __DATA.__data: 0x2cb0

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libxml2.2.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 1722
-  Symbols:   908
-  CStrings:  2681
+  Functions: 1727
+  Symbols:   907
+  CStrings:  2688
 
Symbols:
- _listxattr
CStrings:
+ "-[MDSFileProcessor importMetadataFromFileAtURLInternal:altURL:utiType:withImporter:bundleWrapperURL:bundleWrapperImporter:flags:supportValue:filter:diagnostic:performance:pluginUUIDVersionString:dictFSOnlyAttributes:importInodeIdentity:outIdentityChanged:]"
+ "@160@0:8@16@24@32@40@48@56Q64i72{?=QQSSSSSS}76Q104^{task_absolutetime_info=QQQQ}112@120@128{?=QiB}136^B152"
+ "INODE_DEV"
+ "INODE_INO"
+ "INODE_VALID"
+ "IdentityChanged"
+ "_URLByInsertingResolveFlags:"
+ "import identity changed mid-read (dev:%d ino:%llu); discarding"
+ "import object identity differs from vetted (dev:%d ino:%llu vs %d/%llu); discarding"
+ "importMetadataFromFileAtURL:altURL:utiType:withImporter:bundleWrapperURL:bundleWrapperImporter:flags:supportValue:filter:diagnostic:performance:pluginUUIDVersionString:dictFSOnlyAttributes:importInodeIdentity:outIdentityChanged:"
+ "importMetadataFromFileAtURLInternal:altURL:utiType:withImporter:bundleWrapperURL:bundleWrapperImporter:flags:supportValue:filter:diagnostic:performance:pluginUUIDVersionString:dictFSOnlyAttributes:importInodeIdentity:outIdentityChanged:"
- "-[MDSFileProcessor importMetadataFromFileAtURLInternal:altURL:utiType:withImporter:bundleWrapperURL:bundleWrapperImporter:flags:supportValue:filter:diagnostic:performance:pluginUUIDVersionString:dictFSOnlyAttributes:]"
- "@136@0:8@16@24@32@40@48@56Q64i72{?=QQSSSSSS}76Q104^{task_absolutetime_info=QQQQ}112@120@128"
- "importMetadataFromFileAtURL:altURL:utiType:withImporter:bundleWrapperURL:bundleWrapperImporter:flags:supportValue:filter:diagnostic:performance:pluginUUIDVersionString:dictFSOnlyAttributes:"
- "importMetadataFromFileAtURLInternal:altURL:utiType:withImporter:bundleWrapperURL:bundleWrapperImporter:flags:supportValue:filter:diagnostic:performance:pluginUUIDVersionString:dictFSOnlyAttributes:"
```
