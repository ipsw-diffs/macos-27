## PassKitCore

> `/System/Library/PrivateFrameworks/PassKitCore.framework/Versions/A/PassKitCore`

```diff

-1696.3.8.2.0
-  __TEXT.__text: 0x873928
-  __TEXT.__objc_methlist: 0x70568
+1696.4.1.2.0
+  __TEXT.__text: 0x8735bc
+  __TEXT.__objc_methlist: 0x705b8
   __TEXT.__const: 0x18f80
   __TEXT.__swift5_typeref: 0x7ba2
-  __TEXT.__cstring: 0x70191
+  __TEXT.__cstring: 0x70193
   __TEXT.__constg_swiftt: 0x6de8
   __TEXT.__swift5_reflstr: 0x5d2d
   __TEXT.__swift5_fieldmd: 0x73b0

   __TEXT.__swift5_assocty: 0xba0
   __TEXT.__swift5_proto: 0x116c
   __TEXT.__swift5_types: 0x754
-  __TEXT.__swift5_capture: 0x4a3c
-  __TEXT.__oslogstring: 0x37332
+  __TEXT.__swift5_capture: 0x4a24
+  __TEXT.__oslogstring: 0x3734b
   __TEXT.__swift_as_entry: 0x158
   __TEXT.__swift_as_ret: 0x16c
   __TEXT.__swift_as_cont: 0x2e8

   __TEXT.__swift5_types2: 0x4
   __TEXT.__gcc_except_tab: 0x6724
   __TEXT.__ustring: 0x1e76
-  __TEXT.__unwind_info: 0x24bc0
+  __TEXT.__unwind_info: 0x24bb8
   __TEXT.__eh_frame: 0x73d8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __DATA_CONST.__objc_catlist: 0x110
   __DATA_CONST.__objc_protolist: 0x518
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x23de0
+  __DATA_CONST.__objc_selrefs: 0x23e18
   __DATA_CONST.__objc_protorefs: 0x210
   __DATA_CONST.__objc_superrefs: 0x3038
   __DATA_CONST.__objc_arraydata: 0x2ab8
   __DATA_CONST.__got: 0x4940
-  __AUTH_CONST.__const: 0x2f710
+  __AUTH_CONST.__const: 0x2f6c0
   __AUTH_CONST.__cfstring: 0x78d40
-  __AUTH_CONST.__objc_const: 0xcc608
+  __AUTH_CONST.__objc_const: 0xcc698
   __AUTH_CONST.__objc_arrayobj: 0xd68
   __AUTH_CONST.__objc_intobj: 0x10f8
   __AUTH_CONST.__objc_dictobj: 0x15e0

   __AUTH.__data: 0x53f0
   __AUTH.__thread_vars: 0x18
   __AUTH.__thread_bss: 0x8
-  __DATA.__objc_ivar: 0x70b8
+  __DATA.__objc_ivar: 0x70c4
   __DATA.__data: 0x8720
   __DATA.__bss: 0x21598
   __DATA.__common: 0x1c9

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 53325
-  Symbols:   87998
-  CStrings:  21008
+  Functions: 53327
+  Symbols:   88009
+  CStrings:  21009
 
Symbols:
+ -[PKPaymentAuthorizationStateMachine ignoresHostOcclusion]
+ -[PKPaymentAuthorizationStateMachine isAwaitingMerchantSessionReply]
+ -[PKPaymentAuthorizationStateMachine isBeingReplaced]
+ -[PKPaymentAuthorizationStateMachine merchantSessionRequestOutstanding]
+ -[PKPaymentAuthorizationStateMachine setIgnoresHostOcclusion:]
+ -[PKPaymentAuthorizationStateMachine setIsBeingReplaced:]
+ -[PKPaymentAuthorizationStateMachine setMerchantSessionRequestOutstanding:]
+ GCC_except_table138
+ GCC_except_table194
+ GCC_except_table201
+ GCC_except_table210
+ GCC_except_table217
+ GCC_except_table250
+ GCC_except_table265
+ GCC_except_table275
+ _OBJC_IVAR_$_PKPaymentAuthorizationStateMachine._ignoresHostOcclusion
+ _OBJC_IVAR_$_PKPaymentAuthorizationStateMachine._isBeingReplaced
+ _OBJC_IVAR_$_PKPaymentAuthorizationStateMachine._merchantSessionRequestOutstanding
+ ___swift_closure_destructor.54Tm
- GCC_except_table193
- GCC_except_table200
- GCC_except_table203
- GCC_except_table209
- GCC_except_table216
- GCC_except_table261
- GCC_except_table291
- ___swift_closure_destructor.60Tm
CStrings:
+ "Waiting for the merchant session requested by the replaced state machine"
+ "\xe1"
- "[%s] Failed to remove pass %s locally: %@"
```
