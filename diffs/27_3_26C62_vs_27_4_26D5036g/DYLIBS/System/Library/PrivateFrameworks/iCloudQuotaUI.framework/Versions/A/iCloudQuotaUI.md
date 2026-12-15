## iCloudQuotaUI

> `/System/Library/PrivateFrameworks/iCloudQuotaUI.framework/Versions/A/iCloudQuotaUI`

```diff

-301.24.2.9.0
-  __TEXT.__text: 0xa0b1c
-  __TEXT.__objc_methlist: 0x1fec
+301.24.2.10.0
+  __TEXT.__text: 0xa1910
+  __TEXT.__objc_methlist: 0x2034
   __TEXT.__const: 0x75a4
-  __TEXT.__gcc_except_tab: 0x72c
-  __TEXT.__cstring: 0x538a
-  __TEXT.__oslogstring: 0x3d2b
+  __TEXT.__gcc_except_tab: 0x730
+  __TEXT.__cstring: 0x549a
+  __TEXT.__oslogstring: 0x3f1b
   __TEXT.__dlopen_cstrs: 0x218
   __TEXT.__swift5_typeref: 0x760a
   __TEXT.__swift5_reflstr: 0x1532

   __TEXT.__swift_as_ret: 0x78
   __TEXT.__swift5_builtin: 0x3c
   __TEXT.__swift_as_cont: 0x3c
-  __TEXT.__unwind_info: 0x34a0
+  __TEXT.__unwind_info: 0x34d8
   __TEXT.__eh_frame: 0x1298
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x558
+  __DATA_CONST.__const: 0x560
   __DATA_CONST.__objc_classlist: 0x120
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x60
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1dd8
+  __DATA_CONST.__objc_selrefs: 0x1e08
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x60
   __DATA_CONST.__objc_arraydata: 0x478
   __DATA_CONST.__got: 0xae8
-  __AUTH_CONST.__const: 0x4c50
-  __AUTH_CONST.__cfstring: 0x38c0
+  __AUTH_CONST.__const: 0x4c90
+  __AUTH_CONST.__cfstring: 0x39a0
   __AUTH_CONST.__objc_const: 0x4f98
   __AUTH_CONST.__objc_intobj: 0x48
   __AUTH_CONST.__objc_dictobj: 0x398

   __AUTH.__data: 0x1960
   __DATA.__objc_ivar: 0x1f8
   __DATA.__data: 0x2160
-  __DATA.__bss: 0x8390
+  __DATA.__bss: 0x83b0
   __DATA.__common: 0x258
   __DATA_DIRTY.__objc_data: 0x3d8
   __DATA_DIRTY.__data: 0x58

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 3824
-  Symbols:   3402
-  CStrings:  988
+  Functions: 3837
+  Symbols:   3425
+  CStrings:  1002
 
Symbols:
+ -[ICQInAppMessaging _mockOfferAlertForReason:placement:]
+ -[ICQInAppMessaging(SignedOut) _isSignedOutMock]
+ -[ICQInAppMessaging(SignedOut) _isSignedOut]
+ -[ICQInAppMessaging(SignedOut) _signInLink]
+ -[ICQInAppMessaging(SignedOut) _signedOutAIAlertForReason:]
+ -[ICQInAppMessaging(SignedOut) signedOutAIMessageForReason:]
+ GCC_except_table107
+ GCC_except_table24
+ GCC_except_table41
+ GCC_except_table55
+ GCC_except_table56
+ GCC_except_table62
+ GCC_except_table64
+ GCC_except_table65
+ GCC_except_table75
+ GCC_except_table93
+ _ICQUIInAppMessageIdentifierSignInRequired
+ __ICQContentTypeForAIReason
+ __ICQSignedOutAlertCopyKeys.onceToken
+ __ICQSignedOutAlertCopyKeys.table
+ __ICQSignedOutCopyKeys.onceToken
+ __ICQSignedOutCopyKeys.table
+ __OBJC_$_INSTANCE_METHODS_ICQInAppMessaging(U18|SignedOut)
+ ___56-[ICQInAppMessaging _mockOfferAlertForReason:placement:]_block_invoke
+ ____ICQSignedOutAlertCopyKeys_block_invoke
+ ____ICQSignedOutCopyKeys_block_invoke
+ _objc_msgSend$_isSignedOut
+ _objc_msgSend$_isSignedOutMock
+ _objc_msgSend$_mockOfferAlertForReason:placement:
+ _objc_msgSend$_signInLink
+ _objc_msgSend$_signedOutAIAlertForReason:
+ _objc_msgSend$signedOutAIMessageForReason:
- GCC_except_table105
- GCC_except_table35
- GCC_except_table52
- GCC_except_table57
- GCC_except_table58
- GCC_except_table60
- GCC_except_table71
- GCC_except_table91
- __OBJC_$_INSTANCE_METHODS_ICQInAppMessaging(U18)
CStrings:
+ "No primary Apple Account for bundle %{public}@; using signed-out AI-limit copy"
+ "No signed-out %{public}@ alert for bundle %{public}@"
+ "No signed-out %{public}@ copy for bundle %{public}@"
+ "Returning signed-out %{public}@ alert for bundle %{public}@"
+ "Returning signed-out %{public}@ message for bundle %{public}@"
+ "SIGNED_OUT_AI_CANCEL_BUTTON_TITLE"
+ "SIGNED_OUT_AI_CONCISE_TITLE"
+ "SIGNED_OUT_AI_MESSAGE"
+ "SIGNED_OUT_AI_SIGN_IN_BUTTON_TITLE"
+ "SignInRequired"
+ "Unable to find in-app message for reason %{public}@: %{public}@"
+ "fetchAlertForReason:%{public}@ placement:%{public}@ returning alert from icqctl mock offer %{public}@"
+ "https://support.apple.com/127901?cid=mc-ols-icloud-article_127901-macos-62020270"
+ "icqctl signed-out mock is set; using signed-out AI-limit copy"
+ "signInBtnId"
+ "x-apple.systempreferences:com.apple.systempreferences.AppleIDSettings*AppleIDSettings"
- "INTERNET_PRIVACY_OPEN_SYSTEM_STATUS_BUTTON_TITLE"
- "Unable to find in-app message for reason %{public}@"
```
