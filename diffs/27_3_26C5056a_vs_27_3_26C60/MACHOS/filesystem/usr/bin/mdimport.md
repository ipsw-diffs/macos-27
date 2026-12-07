## mdimport

> `/usr/bin/mdimport`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 2465.2.13.400.0
-  __TEXT.__text: 0x294f0
-  __TEXT.__auth_stubs: 0x1de0
-  __TEXT.__objc_stubs: 0x1240
+  __TEXT.__text: 0x29914
+  __TEXT.__auth_stubs: 0x1dd0
+  __TEXT.__objc_stubs: 0x1260
   __TEXT.__objc_methlist: 0xd4
-  __TEXT.__const: 0x14f4
-  __TEXT.__cstring: 0x69f9
-  __TEXT.__oslogstring: 0x916
-  __TEXT.__gcc_except_tab: 0x288
-  __TEXT.__objc_methname: 0xdae
+  __TEXT.__const: 0x1504
+  __TEXT.__cstring: 0x6a20
+  __TEXT.__oslogstring: 0x9a9
+  __TEXT.__gcc_except_tab: 0x294
+  __TEXT.__objc_methname: 0xe19
   __TEXT.__objc_classname: 0x2e
-  __TEXT.__objc_methtype: 0x13a
+  __TEXT.__objc_methtype: 0x149
   __TEXT.__ustring: 0x86
-  __TEXT.__unwind_info: 0x9c8
-  __DATA_CONST.__const: 0x1f50
+  __TEXT.__unwind_info: 0x9d8
+  __DATA_CONST.__const: 0x1f90
   __DATA_CONST.__cfstring: 0x2a60
   __DATA_CONST.__objc_classlist: 0x10
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_superrefs: 0x8
   __DATA_CONST.__objc_intobj: 0x18
-  __DATA_CONST.__auth_got: 0xf00
+  __DATA_CONST.__auth_got: 0xef8
   __DATA_CONST.__got: 0x3f0
   __DATA_CONST.__auth_ptr: 0x40
   __DATA.__objc_const: 0x2c8
-  __DATA.__objc_selrefs: 0x4c8
+  __DATA.__objc_selrefs: 0x4d0
   __DATA.__objc_ivar: 0x2c
   __DATA.__objc_data: 0xa0
   __DATA.__data: 0x1d98

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libxml2.2.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 660
-  Symbols:   614
-  CStrings:  1563
+  Functions: 665
+  Symbols:   613
+  CStrings:  1566
 
Symbols:
- _listxattr
CStrings:
+ "-[MDSFileProcessor importMetadataFromFileAtURLInternal:altURL:utiType:withImporter:bundleWrapperURL:bundleWrapperImporter:flags:supportValue:filter:diagnostic:performance:pluginUUIDVersionString:dictFSOnlyAttributes:importInodeIdentity:outIdentityChanged:]"
+ "@160@0:8@16@24@32@40@48@56Q64i72{?=QQSSSSSS}76Q104^{task_absolutetime_info=QQQQ}112@120@128{?=QiB}136^B152"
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
