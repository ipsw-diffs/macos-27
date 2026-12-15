## DifferentialPrivacy

> `/System/Library/PrivateFrameworks/DifferentialPrivacy.framework/Versions/A/DifferentialPrivacy`

```diff

-800.0.0.0.0
-  __TEXT.__text: 0x4e0e4
+800.80.4.0.2
+  __TEXT.__text: 0x4cdec
   __TEXT.__objc_methlist: 0x3a4c
   __TEXT.__const: 0x8d8
-  __TEXT.__cstring: 0x45cc
+  __TEXT.__cstring: 0x457c
   __TEXT.__oslogstring: 0x3081
   __TEXT.__gcc_except_tab: 0xa40
   __TEXT.__ustring: 0x96
   __TEXT.__constg_swiftt: 0x334
-  __TEXT.__swift5_typeref: 0x335
+  __TEXT.__swift5_typeref: 0x321
   __TEXT.__swift5_fieldmd: 0x430
-  __TEXT.__swift5_reflstr: 0x427
+  __TEXT.__swift5_reflstr: 0x437
   __TEXT.__swift5_types: 0x48
   __TEXT.__swift5_assocty: 0x30
   __TEXT.__swift5_builtin: 0x50

   __TEXT.__swift5_mpenum: 0x10
   __TEXT.__swift5_capture: 0x28
   __TEXT.__unwind_info: 0x17d0
-  __TEXT.__eh_frame: 0x630
+  __TEXT.__eh_frame: 0x618
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __AUTH_CONST.__objc_arrayobj: 0x90
   __AUTH_CONST.__objc_intobj: 0x240
   __AUTH_CONST.__objc_dictobj: 0x28
-  __AUTH_CONST.__auth_got: 0x870
+  __AUTH_CONST.__auth_got: 0x898
   __AUTH.__objc_data: 0xa0
   __DATA.__objc_ivar: 0x360
   __DATA.__data: 0x308

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 1794
-  Symbols:   3704
-  CStrings:  806
+  Functions: 1793
+  Symbols:   3703
+  CStrings:  803
 
Symbols:
+ -[NSData(OneHotValidation) isValidZeroOrOneHotVectorReturningIndex:error:]
+ _kDPZeroHotBitValue
+ _objc_msgSend$isValidZeroOrOneHotVectorReturningIndex:error:
- -[NSData(OneHotValidation) isValidOneHotVectorReturningIndex:error:]
- _objc_msgSend$isValidOneHotVectorReturningIndex:error:
- _objc_msgSend$randomZeroMeanFloatVectorWithLength:stddev:
- _symbolic Sd5value_Sd5limitt
CStrings:
+ " is below the minimum "
+ " required for distributed rounding"
+ "Vector is empty or not one-hot or zero-hot, contains %lu bits"
- " because it is outside the representable range"
- " exceeds integer range limit "
- " exceeds safe headroom limit "
- " value cannot be converted to "
- "Swift/Integers.swift"
- "Vector is not one-hot contains %lu 1 bits"
```
