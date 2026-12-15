## PassKitUI

> `/System/Library/PrivateFrameworks/PassKitUI.framework/Versions/A/PassKitUI`

```diff

-388.1.0.0.0
-  __TEXT.__text: 0x1c5d4
-  __TEXT.__objc_methlist: 0x2798
+388.1.1.0.0
+  __TEXT.__text: 0x1ce00
+  __TEXT.__objc_methlist: 0x2800
   __TEXT.__const: 0x3d0
-  __TEXT.__oslogstring: 0x399
-  __TEXT.__cstring: 0x130c
-  __TEXT.__gcc_except_tab: 0xac
-  __TEXT.__unwind_info: 0x8e8
+  __TEXT.__oslogstring: 0x3cf
+  __TEXT.__cstring: 0x130e
+  __TEXT.__gcc_except_tab: 0xc4
+  __TEXT.__unwind_info: 0x928
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x250
+  __DATA_CONST.__const: 0x270
   __DATA_CONST.__objc_classlist: 0x150
   __DATA_CONST.__objc_catlist: 0x90
   __DATA_CONST.__objc_protolist: 0x80
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x22f8
+  __DATA_CONST.__objc_selrefs: 0x2378
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0xf0
   __DATA_CONST.__objc_arraydata: 0x20
   __DATA_CONST.__got: 0x6e8
-  __AUTH_CONST.__const: 0x760
+  __AUTH_CONST.__const: 0x7e0
   __AUTH_CONST.__cfstring: 0x1ac0
-  __AUTH_CONST.__objc_const: 0x60a0
+  __AUTH_CONST.__objc_const: 0x6100
   __AUTH_CONST.__objc_intobj: 0x90
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH_CONST.__auth_got: 0x438
   __AUTH.__objc_data: 0xc80
   __AUTH.__data: 0x8
-  __DATA.__objc_ivar: 0x2ec
+  __DATA.__objc_ivar: 0x2f4
   __DATA.__data: 0x600
   __DATA.__bss: 0x68
   __DATA_DIRTY.__objc_data: 0xa0

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 699
-  Symbols:   2522
-  CStrings:  271
+  Functions: 713
+  Symbols:   2559
+  CStrings:  273
 
Symbols:
+ -[PKPaymentUIViewController _makePaymentUIInterface:preferContinuity:merchantSessionRequestInFlight:]
+ -[PKPaymentUIViewController _showViewController:completion:]
+ -[PKPaymentUIViewController _startPaymentUIInterface:]
+ -[PKPaymentUIViewController _swapToViewController:replacingInterface:]
+ -[PKPaymentUIViewController _switchToContinuityBecauseSheetIsOccludedForInterface:]
+ -[PKPaymentUIViewController paymentHardwareStatus]
+ -[PKPaymentUIViewController paymentUIInterface]
+ -[PKPaymentUIViewController paymentUIViewController:preferContinuity:merchantSessionRequestInFlight:]
+ -[PKPaymentUIViewController setPaymentHardwareStatus:]
+ -[PKPaymentUIViewController setPaymentUIInterface:]
+ GCC_except_table60
+ _OBJC_IVAR_$_PKPaymentUIViewController._paymentHardwareStatus
+ _OBJC_IVAR_$_PKPaymentUIViewController._paymentUIInterface
+ ___101-[PKPaymentUIViewController _makePaymentUIInterface:preferContinuity:merchantSessionRequestInFlight:]_block_invoke
+ ___60-[PKPaymentUIViewController _showViewController:completion:]_block_invoke
+ ___70-[PKPaymentUIViewController _swapToViewController:replacingInterface:]_block_invoke
+ ___70-[PKPaymentUIViewController _swapToViewController:replacingInterface:]_block_invoke_2
+ ___block_descriptor_32_e30_v32?0"NSError"8{CGSize=dd}16l
+ ___block_descriptor_48_e8_32w40w_e5_v8?0l
+ ___block_descriptor_56_e8_32s40s48s_e5_v8?0l
+ ___copy_helper_block_e8_32w40w
+ ___destroy_helper_block_e8_32w40w
+ _objc_msgSend$_makePaymentUIInterface:preferContinuity:merchantSessionRequestInFlight:
+ _objc_msgSend$_showViewController:completion:
+ _objc_msgSend$_startPaymentUIInterface:
+ _objc_msgSend$_swapToViewController:replacingInterface:
+ _objc_msgSend$_switchToContinuityBecauseSheetIsOccludedForInterface:
+ _objc_msgSend$addSubview:positioned:relativeTo:
+ _objc_msgSend$deactivateConstraints:
+ _objc_msgSend$invalidate
+ _objc_msgSend$paymentHardwareStatus
+ _objc_msgSend$paymentUIInterface
+ _objc_msgSend$paymentUIViewController:preferContinuity:merchantSessionRequestInFlight:
+ _objc_msgSend$prepareForReplacement
+ _objc_msgSend$removeFromParentViewController
+ _objc_msgSend$setMerchantSessionRequestInFlight:
+ _objc_msgSend$setOccludedAtStartHandler:
+ _objc_msgSend$setPaymentUIInterface:
+ _objc_msgSend$setPrefersContinuityAuthorization:
- -[PKPaymentUIViewController paymentUIViewController:]
- _objc_msgSend$paymentUIViewController:
CStrings:
+ "("
+ "Payment sheet occluded at start, switching to Handoff"
```
