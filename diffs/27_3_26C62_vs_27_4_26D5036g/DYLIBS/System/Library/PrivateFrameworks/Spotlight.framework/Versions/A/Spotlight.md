## Spotlight

> `/System/Library/PrivateFrameworks/Spotlight.framework/Versions/A/Spotlight`

```diff

-2465.2.13.400.0
-  __TEXT.__text: 0xe91e4
-  __TEXT.__objc_methlist: 0x5864
+2465.3.1.0.0
+  __TEXT.__text: 0xe973c
+  __TEXT.__objc_methlist: 0x58c4
   __TEXT.__const: 0x2640
   __TEXT.__gcc_except_tab: 0x43fc
   __TEXT.__cstring: 0x6f61
-  __TEXT.__oslogstring: 0x5c3f
+  __TEXT.__oslogstring: 0x5c7f
   __TEXT.__ustring: 0x32
   __TEXT.__constg_swiftt: 0xa3c
   __TEXT.__swift5_typeref: 0xe89
   __TEXT.__swift5_reflstr: 0x7e7
   __TEXT.__swift5_fieldmd: 0x84c
   __TEXT.__swift5_types: 0x9c
-  __TEXT.__swift5_protos: 0x18
   __TEXT.__swift5_proto: 0x14c
+  __TEXT.__swift5_protos: 0x18
   __TEXT.__swift_as_entry: 0xd4
   __TEXT.__swift_as_ret: 0xc4
   __TEXT.__swift_as_cont: 0x16c
   __TEXT.__swift5_capture: 0x6c0
   __TEXT.__swift5_assocty: 0x168
   __TEXT.__swift5_builtin: 0x3c
-  __TEXT.__unwind_info: 0x3158
+  __TEXT.__unwind_info: 0x3168
   __TEXT.__eh_frame: 0x1d08
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
   __DATA_CONST.__const: 0xd08
-  __DATA_CONST.__objc_classlist: 0x2d0
+  __DATA_CONST.__objc_classlist: 0x2d8
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x78
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x48d0
+  __DATA_CONST.__objc_selrefs: 0x4900
   __DATA_CONST.__objc_superrefs: 0x1b0
   __DATA_CONST.__objc_arraydata: 0xa18
-  __DATA_CONST.__got: 0x1648
-  __AUTH_CONST.__const: 0x4b28
+  __DATA_CONST.__got: 0x1650
+  __AUTH_CONST.__const: 0x4b08
   __AUTH_CONST.__cfstring: 0x7020
-  __AUTH_CONST.__objc_const: 0x8928
+  __AUTH_CONST.__objc_const: 0x89b8
   __AUTH_CONST.__weak_auth_got: 0x10
   __AUTH_CONST.__objc_intobj: 0x8d0
   __AUTH_CONST.__objc_arrayobj: 0x2a0
   __AUTH_CONST.__objc_dictobj: 0xc8
   __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH_CONST.__auth_got: 0x18b8
-  __AUTH.__objc_data: 0x9f0
+  __AUTH.__objc_data: 0xa40
   __AUTH.__data: 0x88
   __DATA.__objc_ivar: 0x634
   __DATA.__data: 0xc80

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 3548
-  Symbols:   6973
-  CStrings:  1533
+  Functions: 3553
+  Symbols:   6989
+  CStrings:  1534
 
Symbols:
+ +[SPKQueryKindFilter _setTokensForTestingEmail:other:]
+ +[SPKQueryKindFilter emailTokens]
+ +[SPKQueryKindFilter normalizedQuery:]
+ +[SPKQueryKindFilter otherKindTokens]
+ +[SPKQueryKindFilter preheat]
+ +[SPKQueryKindFilter queryHasKindFilter:]
+ +[SPKQueryKindFilter rangeOfFirstMarkerInNormalizedQuery:fromIndex:]
+ _OBJC_CLASS_$_SPKQueryKindFilter
+ _OBJC_METACLASS_$_SPKQueryKindFilter
+ __OBJC_$_CLASS_METHODS_SPKQueryKindFilter
+ __OBJC_CLASS_RO_$_SPKQueryKindFilter
+ __OBJC_METACLASS_RO_$_SPKQueryKindFilter
+ ___ensureTokensLoaded_block_invoke
+ _extractMarkerPrefix
+ _objc_msgSend$emailTokens
+ _objc_msgSend$normalizedQuery:
+ _objc_msgSend$otherKindTokens
+ _objc_msgSend$queryHasKindFilter:
+ _objc_msgSend$rangeOfFirstMarkerInNormalizedQuery:fromIndex:
- ___35+[SPKMailKindTokenStripper preheat]_block_invoke
- ___57+[SPKMailKindTokenStripper classifyQuery:forwardedQuery:]_block_invoke
- _buildTokenLists
CStrings:
+ "[SPKQueryKindFilter] Could not locate com.apple.Metadata bundle"
+ "[qid=%lu] Suppressing transcript query: kind: filter in query"
- "[SPKMailKindTokenStripper] Could not locate com.apple.Metadata bundle"
```
