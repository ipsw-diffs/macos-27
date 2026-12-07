## AppleMediaServices

> `/System/Library/PrivateFrameworks/AppleMediaServices.framework/Versions/A/AppleMediaServices`

```diff

 10.2.18.0.0
-  __TEXT.__text: 0x913e68
+  __TEXT.__text: 0x913edc
   __TEXT.__lazy_helpers: 0x2e98
   __TEXT.__objc_methlist: 0x25a14
   __TEXT.__const: 0xbc2e8
   __TEXT.__dlopen_cstrs: 0x8f8
-  __TEXT.__cstring: 0x2e5b2
+  __TEXT.__cstring: 0x2e5b7
   __TEXT.__swift5_typeref: 0x8129
   __TEXT.__swift5_reflstr: 0x4bbe
   __TEXT.__swift5_assocty: 0x10f8

   __TEXT.__oslogstring: 0x32273
   __TEXT.__gcc_except_tab: 0x54e8
   __TEXT.__ustring: 0x262
-  __TEXT.__unwind_info: 0x17b18
+  __TEXT.__unwind_info: 0x17b20
   __TEXT.__eh_frame: 0x18d38
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
Functions:
~ -[AMSDelegateAction description] : 172 -> 188
~ -[AMSDialogAction description] : 280 -> 308
~ -[AMSDialogRequest description] : 212 -> 228
~ ___67-[AMSMediaTokenService _tokenRequestPromiseWithPrivateAccessToken:]_block_invoke : 1076 -> 1064
~ +[AMSPaymentSheetPerformanceMetrics _clientBuildType] : 12 -> 56
~ ___44-[AMSPaymentSheetTask _performInProcessTask]_block_invoke : 892 -> 896
~ -[AMSPaymentSheetTask _recordAuthenticationTimingEventWithMethod:startTime:endTime:challengeRenderTime:success:] : 1804 -> 1796
~ ___34-[AMSPurchaseTask performPurchase]_block_invoke : 2628 -> 2636
~ -[AMSURLProtocolHandler _handleResponse:task:] : 2184 -> 2216
~ sub_19c718e5c -> sub_19c72fedc : 88 -> 76
CStrings:
+ "<private>"
- "seed"
```
