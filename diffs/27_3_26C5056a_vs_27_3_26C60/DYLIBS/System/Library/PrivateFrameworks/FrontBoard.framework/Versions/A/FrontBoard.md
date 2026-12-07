## FrontBoard

> `/System/Library/PrivateFrameworks/FrontBoard.framework/Versions/A/FrontBoard`

```diff

 1153.3.2.0.0
-  __TEXT.__text: 0x80b20
-  __TEXT.__objc_methlist: 0x5500
+  __TEXT.__text: 0x81974
+  __TEXT.__objc_methlist: 0x5510
   __TEXT.__const: 0x2ac
-  __TEXT.__cstring: 0xabdd
-  __TEXT.__oslogstring: 0x5d2e
+  __TEXT.__cstring: 0xad98
+  __TEXT.__oslogstring: 0x5f66
   __TEXT.__gcc_except_tab: 0xafc
   __TEXT.__dlopen_cstrs: 0x58
-  __TEXT.__unwind_info: 0x29c8
+  __TEXT.__unwind_info: 0x29d8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x248
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x34d8
+  __DATA_CONST.__objc_selrefs: 0x34e0
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x210
   __DATA_CONST.__objc_arraydata: 0x20
-  __DATA_CONST.__got: 0x890
+  __DATA_CONST.__got: 0x898
   __AUTH_CONST.__const: 0x2b90
-  __AUTH_CONST.__cfstring: 0x8b00
+  __AUTH_CONST.__cfstring: 0x8be0
   __AUTH_CONST.__objc_const: 0xaed8
   __AUTH_CONST.__objc_intobj: 0x30
   __AUTH_CONST.__objc_arrayobj: 0x30

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 3027
-  Symbols:   5805
-  CStrings:  1690
+  Functions: 3032
+  Symbols:   5810
+  CStrings:  1711
 
Symbols:
+ -[FBSystemService _vetActionsInOptions:withMode:reason:]
+ _FBSOpenApplicationOptionKeyActions
+ ___BSSafeCast
+ __os_feature_enabled_impl
+ _objc_msgSend$_vetActionsInOptions:withMode:reason:
CStrings:
+ "Actions with replies are disallowed for %s."
+ "Disallowed action for %s."
+ "Invalid action for %s."
+ "Invalid actions for %s."
+ "UIKit"
+ "Un-trusted clients may no longer open view-service apps."
+ "[FBSystemService][%{public}@] Allowing un-trusted request from %{public}@ for validated URL."
+ "[FBSystemService][%{public}@] Allowing un-trusted request from %{public}@ for validated open-document URL."
+ "[FBSystemService][%{public}@] Allowing un-trusted request from %{public}@ for validated payload."
+ "[FBSystemService][%{public}@] Allowing un-trusted request from %{public}@ for validated user activity."
+ "[FBSystemService][%{public}@] Trusting open request from %{public}@ for allow-listed background activation."
+ "[FBSystemService][%{public}@] Trusting open request from %{public}@ for debugging."
+ "[FBSystemService][%{public}@] Trusting open request from %{public}@ for entitlement."
+ "[FBSystemService][%{public}@] Trusting open request from %{public}@ for legacy sensitive URL request."
+ "[FBSystemService][%{public}@] Trusting open request from %{public}@ for view-service background activation."
+ "allow-listed background activation"
+ "app_viewservices_independence"
+ "legacy sensitive URL request"
+ "reason != ((void*)0)"
+ "reason cannot be zero length"
+ "validated URL"
+ "validated open-document URL"
+ "validated payload"
+ "validated user activity"
+ "view-service background activation"
- "[FBSystemService][%{public}@] Allowing un-trusted request from %{public}@."
- "[FBSystemService][%{public}@] Trusting allow-listed background activation from %{public}@."
- "[FBSystemService][%{public}@] Trusting entitled client %{public}@."
- "[FBSystemService][%{public}@] Trusting legacy sensitive URL request from %{public}@."
```
