## Safari

> `/System/Library/PrivateFrameworks/Safari.framework/Versions/A/Safari`

```diff

-626.1.17.0.0
-  __TEXT.__text: 0x7f6508
-  __TEXT.__objc_methlist: 0x616dc
-  __TEXT.__cstring: 0x44268
+626.1.17.11.5
+  __TEXT.__text: 0x7f708c
+  __TEXT.__objc_methlist: 0x617e4
+  __TEXT.__cstring: 0x442b8
   __TEXT.__gcc_except_tab: 0xd0af0
   __TEXT.__const: 0xa9a8
   __TEXT.__ustring: 0x11af4

   __TEXT.__swift_as_cont: 0x1d8
   __TEXT.__swift5_protos: 0xc
   __TEXT.__swift5_mpenum: 0x10
-  __TEXT.__unwind_info: 0x435b8
+  __TEXT.__unwind_info: 0x43600
   __TEXT.__eh_frame: 0x3538
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x4860
-  __DATA_CONST.__objc_classlist: 0x2400
+  __DATA_CONST.__const: 0x4880
+  __DATA_CONST.__objc_classlist: 0x2408
   __DATA_CONST.__objc_catlist: 0x318
   __DATA_CONST.__objc_nlcatlist: 0x8
   __DATA_CONST.__objc_protolist: 0x12b8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x35b98
+  __DATA_CONST.__objc_selrefs: 0x35c08
   __DATA_CONST.__objc_protorefs: 0x2d0
   __DATA_CONST.__objc_superrefs: 0x19c0
   __DATA_CONST.__objc_arraydata: 0xc10
-  __DATA_CONST.__got: 0x4d20
-  __AUTH_CONST.__const: 0x218a8
+  __DATA_CONST.__got: 0x4d28
+  __AUTH_CONST.__const: 0x218f8
   __AUTH_CONST.__cfstring: 0x39500
-  __AUTH_CONST.__objc_const: 0x8e088
+  __AUTH_CONST.__objc_const: 0x8e228
   __AUTH_CONST.__weak_auth_got: 0x18
   __AUTH_CONST.__objc_intobj: 0x14a0
   __AUTH_CONST.__objc_dictobj: 0x5f0

   __AUTH_CONST.__objc_arrayobj: 0x588
   __AUTH_CONST.__objc_floatobj: 0x10
   __AUTH_CONST.__auth_got: 0x3fc8
-  __AUTH.__objc_data: 0x11178
+  __AUTH.__objc_data: 0x111c8
   __AUTH.__data: 0x20c0
-  __DATA.__objc_ivar: 0x699c
+  __DATA.__objc_ivar: 0x69b0
   __DATA.__data: 0x108b0
   __DATA.__objc_stublist: 0x20
   __DATA.__bss: 0x6090

   - /usr/lib/swift/libswift_DarwinFoundation1.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 43006
-  Symbols:   84743
-  CStrings:  11091
+  Functions: 43031
+  Symbols:   84798
+  CStrings:  11093
 
Symbols:
+ -[CALayer(SafariExtras) _safari_addAllPreCommitAnimations]
+ -[CALayer(SafariExtras) _safari_addAnimation:forKey:duration:timingFunction:completionItem:]
+ -[CALayer(SafariExtras) _safari_pendingPreCommitAnimations]
+ -[CALayer(SafariExtras) _safari_removePreCommitAnimationsForKey:]
+ -[CALayer(SafariExtras) _safari_removePreCommitAnimationsPassingTest:]
+ -[CALayer(SafariExtras) safari_addPreCommitAnimation:forKey:]
+ -[CALayer(SafariExtras) safari_pendingAnimationForKey:]
+ -[CALayer(SafariExtras) safari_pendingAnimationKeys]
+ -[CALayer(SafariExtras) safari_removeAllPendingAnimations]
+ -[CALayer(SafariExtras) safari_removePendingAnimationForKey:]
+ -[_SafariPendingAnimation .cxx_destruct]
+ -[_SafariPendingAnimation animation]
+ -[_SafariPendingAnimation completionItem]
+ -[_SafariPendingAnimation duration]
+ -[_SafariPendingAnimation key]
+ -[_SafariPendingAnimation setAnimation:]
+ -[_SafariPendingAnimation setCompletionItem:]
+ -[_SafariPendingAnimation setDuration:]
+ -[_SafariPendingAnimation setKey:]
+ -[_SafariPendingAnimation setTimingFunction:]
+ -[_SafariPendingAnimation timingFunction]
+ _OBJC_CLASS_$_CATransactionCompletionItem
+ _OBJC_CLASS_$__SafariPendingAnimation
+ _OBJC_IVAR_$__SafariPendingAnimation._animation
+ _OBJC_IVAR_$__SafariPendingAnimation._completionItem
+ _OBJC_IVAR_$__SafariPendingAnimation._duration
+ _OBJC_IVAR_$__SafariPendingAnimation._key
+ _OBJC_IVAR_$__SafariPendingAnimation._timingFunction
+ _OBJC_METACLASS_$__SafariPendingAnimation
+ __OBJC_$_INSTANCE_METHODS__SafariPendingAnimation
+ __OBJC_$_INSTANCE_VARIABLES__SafariPendingAnimation
+ __OBJC_$_PROP_LIST__SafariPendingAnimation
+ __OBJC_CLASS_RO_$__SafariPendingAnimation
+ __OBJC_METACLASS_RO_$__SafariPendingAnimation
+ ___52-[CALayer(SafariExtras) safari_pendingAnimationKeys]_block_invoke
+ ___61-[CALayer(SafariExtras) safari_addPreCommitAnimation:forKey:]_block_invoke
+ ___65-[CALayer(SafariExtras) _safari_removePreCommitAnimationsForKey:]_block_invoke
+ ___92-[CALayer(SafariExtras) _safari_addAnimation:forKey:duration:timingFunction:completionItem:]_block_invoke
+ ___block_descriptor_32_e43_"NSString"16?0"_SafariPendingAnimation"8l
+ ___block_descriptor_40_e8_32s_e33_B16?0"_SafariPendingAnimation"8l
+ _objc_msgSend$_safari_addAllPreCommitAnimations
+ _objc_msgSend$_safari_addAnimation:forKey:duration:timingFunction:completionItem:
+ _objc_msgSend$_safari_pendingPreCommitAnimations
+ _objc_msgSend$_safari_removePreCommitAnimationsForKey:
+ _objc_msgSend$_safari_removePreCommitAnimationsPassingTest:
+ _objc_msgSend$animationTimingFunction
+ _objc_msgSend$completionItem
+ _objc_msgSend$safari_addPreCommitAnimation:forKey:
+ _objc_msgSend$safari_pendingAnimationForKey:
+ _objc_msgSend$safari_pendingAnimationKeys
+ _objc_msgSend$safari_removeAllPendingAnimations
+ _objc_msgSend$safari_removePendingAnimationForKey:
+ _objc_msgSend$setAnimation:
+ _objc_msgSend$setCompletionItem:
+ _pendingPreCommitAnimationsAssociatedObjectKey
CStrings:
+ "@\"NSString\"16@?0@\"_SafariPendingAnimation\"8"
+ "B16@?0@\"_SafariPendingAnimation\"8"
```
