## PosterUIFoundation

> `/System/iOSSupport/System/Library/PrivateFrameworks/PosterUIFoundation.framework/Versions/A/PosterUIFoundation`

```diff

-355.3.12.0.0
-  __TEXT.__text: 0x96c78
-  __TEXT.__objc_methlist: 0xb044
+355.4.1.0.0
+  __TEXT.__text: 0x96ca4
+  __TEXT.__objc_methlist: 0xb04c
   __TEXT.__const: 0xe44
   __TEXT.__cstring: 0x6aa3
   __TEXT.__oslogstring: 0x4451

   __TEXT.__swift5_proto: 0x28
   __TEXT.__swift5_types: 0x2c
   __TEXT.__swift5_capture: 0x30
-  __TEXT.__unwind_info: 0x3500
+  __TEXT.__unwind_info: 0x3508
   __TEXT.__eh_frame: 0x40
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __DATA_CONST.__objc_catlist: 0xe8
   __DATA_CONST.__objc_protolist: 0x1d0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5bf0
+  __DATA_CONST.__objc_selrefs: 0x5bf8
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x430
   __DATA_CONST.__objc_arraydata: 0x1a60

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 4287
-  Symbols:   9998
+  Functions: 4288
+  Symbols:   10000
   CStrings:  1575
 
Symbols:
+ -[_PUIPosterEnqueuedSnapshot extendPathValidityForExecution]
+ _objc_msgSend$extendPathValidityForExecution
Functions:
~ -[PUIPosterSnapshotter _mainQueue_executeNextSnapshotIfPossible] : 904 -> 912
~ -[PUIPosterSnapshotter installRequestAsActive:completion:] : 300 -> 308
~ -[_PUIPosterEnqueuedSnapshot initWithRequest:destinationProvider:completion:] : 644 -> 596
+ -[_PUIPosterEnqueuedSnapshot extendPathValidityForExecution]
```
