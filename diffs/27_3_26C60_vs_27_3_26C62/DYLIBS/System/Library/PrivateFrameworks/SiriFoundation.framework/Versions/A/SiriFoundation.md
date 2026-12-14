## SiriFoundation

> `/System/Library/PrivateFrameworks/SiriFoundation.framework/Versions/A/SiriFoundation`

```diff

-3610.8.2.0.0
-  __TEXT.__text: 0xef9c
-  __TEXT.__objc_methlist: 0x1264
-  __TEXT.__const: 0x7c
-  __TEXT.__cstring: 0x298a
-  __TEXT.__oslogstring: 0x1d1e
+3610.8.2.14.1
+  __TEXT.__text: 0xf05c
+  __TEXT.__objc_methlist: 0x127c
+  __TEXT.__const: 0x84
+  __TEXT.__cstring: 0x29ee
+  __TEXT.__oslogstring: 0x1d7b
   __TEXT.__gcc_except_tab: 0x20
   __TEXT.__unwind_info: 0x668
   __TEXT.__objc_stubs: 0x0

   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xea8
+  __DATA_CONST.__objc_selrefs: 0xec0
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x40
   __DATA_CONST.__objc_arraydata: 0x30
-  __DATA_CONST.__got: 0x1e8
+  __DATA_CONST.__got: 0x1f0
   __AUTH_CONST.__const: 0x3d0
-  __AUTH_CONST.__cfstring: 0x1920
+  __AUTH_CONST.__cfstring: 0x1940
   __AUTH_CONST.__objc_const: 0x1d10
   __AUTH_CONST.__objc_intobj: 0x78
   __AUTH_CONST.__objc_arrayobj: 0x18

   - /System/Library/PrivateFrameworks/login.framework/Versions/A/login
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 436
-  Symbols:   1183
-  CStrings:  441
+  Functions: 437
+  Symbols:   1188
+  CStrings:  444
 
Symbols:
+ +[SRFInvocationSuppressor _launchVoiceTriggerUserEnabledForVoiceTriggerEnabled:suppressionPendingRestore:]
+ GCC_except_table10
+ __OBJC_$_CLASS_METHODS_SRFInvocationSuppressor
+ _objc_msgSend$_launchVoiceTriggerUserEnabledForVoiceTriggerEnabled:suppressionPendingRestore:
+ _objc_msgSend$boolForKey:
+ _objc_msgSend$setBool:forKey:
- GCC_except_table9
CStrings:
+ "%s Launch voice trigger state: enabled=%d userEnabled=%d pendingRestore=%d -> userEnabled=%d"
+ "-[SRFInvocationSuppressor verifyVoiceTriggerSuppressionState]"
+ "VoiceTriggerSuppressionPendingRestore"
```
