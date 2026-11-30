## AppleNeuralEngine

> `/System/Library/PrivateFrameworks/AppleNeuralEngine.framework/Versions/A/AppleNeuralEngine`

```diff

-382.202.0.0.0
-  __TEXT.__text: 0x6485c
-  __TEXT.__objc_methlist: 0x2ecc
+382.202.2.0.0
+  __TEXT.__text: 0x64bc8
+  __TEXT.__objc_methlist: 0x2ee4
   __TEXT.__const: 0x2d8
-  __TEXT.__oslogstring: 0xc95e
+  __TEXT.__oslogstring: 0xca25
   __TEXT.__cstring: 0x3d84
-  __TEXT.__gcc_except_tab: 0x7260
+  __TEXT.__gcc_except_tab: 0x72d4
   __TEXT.__ustring: 0xb76
-  __TEXT.__unwind_info: 0x1fa0
+  __TEXT.__unwind_info: 0x1fb8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x10
-  __DATA_CONST.__objc_selrefs: 0x1bc0
+  __DATA_CONST.__objc_selrefs: 0x1bd0
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0xe0
   __DATA_CONST.__objc_arraydata: 0x128
-  __DATA_CONST.__got: 0x320
+  __DATA_CONST.__got: 0x328
   __AUTH_CONST.__const: 0xe30
   __AUTH_CONST.__cfstring: 0x5380
   __AUTH_CONST.__objc_const: 0x41d0

   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_intobj: 0x30
   __AUTH_CONST.__objc_arrayobj: 0x78
-  __AUTH_CONST.__auth_got: 0x608
+  __AUTH_CONST.__auth_got: 0x610
   __AUTH.__objc_data: 0x2d0
   __DATA.__objc_ivar: 0x268
   __DATA.__data: 0x728

   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsandbox.1.dylib
-  Functions: 1904
-  Symbols:   3121
-  CStrings:  1577
+  Functions: 1909
+  Symbols:   3127
+  CStrings:  1580
 
Symbols:
+ +[_ANECloneHelper stageFileAtPath:toPath:]
+ +[_ANEVirtualClient canSendScratchPadPath:fittingLength:toHostInterfaceVersion:]
+ GCC_except_table137
+ GCC_except_table143
+ GCC_except_table146
+ GCC_except_table156
+ GCC_except_table173
+ GCC_except_table175
+ GCC_except_table189
+ GCC_except_table193
+ GCC_except_table196
+ GCC_except_table201
+ GCC_except_table208
+ GCC_except_table214
+ GCC_except_table222
+ __ZTISt9exception
+ ___cxa_end_catch
+ _objc_msgSend$canSendScratchPadPath:fittingLength:toHostInterfaceVersion:
+ _objc_msgSend$stageFileAtPath:toPath:
- GCC_except_table141
- GCC_except_table144
- GCC_except_table150
- GCC_except_table157
- GCC_except_table174
- GCC_except_table180
- GCC_except_table190
- GCC_except_table194
- GCC_except_table200
- GCC_except_table207
- GCC_except_table211
- GCC_except_table221
- GCC_except_table49
CStrings:
+ "%@: scratchPadPath (%zu bytes) is too long and host interface 0x%x cannot survive an unparseable program; not sending"
+ "%s:%d MIL parse threw a non-standard exception"
+ "%s:%d MIL parse threw: %{public}s"
```
