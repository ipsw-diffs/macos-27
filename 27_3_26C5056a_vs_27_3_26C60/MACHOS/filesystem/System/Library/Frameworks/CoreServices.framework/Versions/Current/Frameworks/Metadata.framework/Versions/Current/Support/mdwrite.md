## mdwrite

> `/System/Library/Frameworks/CoreServices.framework/Versions/Current/Frameworks/Metadata.framework/Versions/Current/Support/mdwrite`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__got`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 2465.2.13.400.0
-  __TEXT.__text: 0x130e8
+  __TEXT.__text: 0x135e0
   __TEXT.__auth_stubs: 0x1380
-  __TEXT.__objc_stubs: 0x1780
+  __TEXT.__objc_stubs: 0x17e0
   __TEXT.__objc_methlist: 0x5fc
-  __TEXT.__const: 0x1b0
-  __TEXT.__cstring: 0x165a
-  __TEXT.__oslogstring: 0x6f6
-  __TEXT.__gcc_except_tab: 0x2d0
-  __TEXT.__objc_methname: 0x1453
+  __TEXT.__const: 0x1c0
+  __TEXT.__cstring: 0x1413
+  __TEXT.__oslogstring: 0x79b
+  __TEXT.__gcc_except_tab: 0x2cc
+  __TEXT.__objc_methname: 0x148d
   __TEXT.__objc_classname: 0xb9
   __TEXT.__objc_methtype: 0x589
-  __TEXT.__unwind_info: 0x700
-  __DATA_CONST.__const: 0xf48
-  __DATA_CONST.__cfstring: 0xb80
+  __TEXT.__unwind_info: 0x720
+  __DATA_CONST.__const: 0xfc8
+  __DATA_CONST.__cfstring: 0xb60
   __DATA_CONST.__objc_classlist: 0x48
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x10

   __DATA_CONST.__got: 0x398
   __DATA_CONST.__auth_ptr: 0x18
   __DATA.__objc_const: 0x968
-  __DATA.__objc_selrefs: 0x648
+  __DATA.__objc_selrefs: 0x660
   __DATA.__objc_ivar: 0x50
   __DATA.__objc_data: 0x2d0
   __DATA.__data: 0x14c

   - /System/Library/PrivateFrameworks/SpotlightServerKit.framework/Versions/A/SpotlightServerKit
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 446
+  Functions: 454
   Symbols:   437
-  CStrings:  534
+  CStrings:  535
 
CStrings:
+ ".."
+ "Can't enumerate ./Contents in Contents.bom from label bundle URL %@"
+ "Can't serialize label attributes for kind \"%@\""
+ "lengthOfBytesUsingEncoding:"
+ "pathComponents"
+ "rangeOfString:"
+ "short write"
+ "write() wrote %zd of %ld bytes to label file (%s)"
- "%s (%s:%d) failed assertion -- Can't initialize MDLabel from URL \"%@\""
- "%s (%s:%d) failed assertion -- Couldn't BOMBomEnumeratorNew(bom, fso)"
- "%s (%s:%d) failed assertion -- Couldn't BOMBomGetFSObjectAtPath(bom, \"./Contents\")"
- "%s (%s:%d) failed assertion -- write() failed to write %ld bytes (%s)"
- "-[MDLabelWriter writeLabelWithAttributes:uuid:toDomain:willOverride:completionBlock:]"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/Spotlight/spotlight/mdwrite/MDLabelServices.m"
- "doLabelSetAttributes_block_invoke"
```
