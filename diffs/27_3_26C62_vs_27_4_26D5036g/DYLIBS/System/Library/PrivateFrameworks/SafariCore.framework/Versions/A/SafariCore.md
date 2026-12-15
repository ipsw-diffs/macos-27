## SafariCore

> `/System/Library/PrivateFrameworks/SafariCore.framework/Versions/A/SafariCore`

```diff

-626.1.17.11.6
-  __TEXT.__text: 0x23219c
-  __TEXT.__objc_methlist: 0xdfa4
+626.2.3.11.1
+  __TEXT.__text: 0x2329f4
+  __TEXT.__objc_methlist: 0xdfd4
   __TEXT.__const: 0x8d14
   __TEXT.__gcc_except_tab: 0x8384
-  __TEXT.__cstring: 0x1a56b
+  __TEXT.__cstring: 0x1a5cb
   __TEXT.__ustring: 0x1dd8
   __TEXT.__oslogstring: 0xf3b1
   __TEXT.__dlopen_cstrs: 0x157

   __TEXT.__swift5_types: 0x274
   __TEXT.__swift5_types2: 0x4
   __TEXT.__swift_as_entry: 0x3a4
-  __TEXT.__swift_as_ret: 0x404
-  __TEXT.__swift_as_cont: 0x80c
+  __TEXT.__swift_as_ret: 0x408
+  __TEXT.__swift_as_cont: 0x810
   __TEXT.__swift5_capture: 0x162c
   __TEXT.__swift5_protos: 0x40
   __TEXT.__swift5_mpenum: 0x18
-  __TEXT.__unwind_info: 0xd180
-  __TEXT.__eh_frame: 0xbd30
+  __TEXT.__unwind_info: 0xd1c0
+  __TEXT.__eh_frame: 0xbd60
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_protolist: 0x208
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x8
-  __DATA_CONST.__objc_selrefs: 0x7d70
+  __DATA_CONST.__objc_selrefs: 0x7d90
   __DATA_CONST.__objc_protorefs: 0xf8
   __DATA_CONST.__objc_superrefs: 0x4c0
   __DATA_CONST.__objc_arraydata: 0x2a98
   __DATA_CONST.__got: 0x1500
-  __AUTH_CONST.__const: 0x10280
-  __AUTH_CONST.__cfstring: 0x1bc00
-  __AUTH_CONST.__objc_const: 0x175a0
+  __AUTH_CONST.__const: 0x102c8
+  __AUTH_CONST.__cfstring: 0x1bc40
+  __AUTH_CONST.__objc_const: 0x175c0
   __AUTH_CONST.__weak_auth_got: 0x18
   __AUTH_CONST.__objc_intobj: 0x930
   __AUTH_CONST.__objc_dictobj: 0x190

   __AUTH.__objc_data: 0xd28
   __AUTH.__data: 0x710
   __DATA.__objc_ivar: 0xd48
-  __DATA.__data: 0x3b30
-  __DATA.__bss: 0xb0b0
+  __DATA.__data: 0x3b50
+  __DATA.__bss: 0xb0e0
   __DATA.__common: 0x88
   __DATA_DIRTY.__objc_data: 0x4548
   __DATA_DIRTY.__data: 0x1a80

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 12674
-  Symbols:   15330
-  CStrings:  5615
+  Functions: 12692
+  Symbols:   15347
+  CStrings:  5618
 
Symbols:
+ +[WBSFeatureAvailability isCameraInSearchFieldEnabled]
+ +[WBSFeatureAvailability isSearchAttachmentsButtonEnabled]
+ -[WBSSavedAccountStore _mergeSavedAccountWithPasskey:toSavedAccountWithPassword:completionHandler:]
+ -[WBSSavedAccountStore _mergeSavedAccountWithPasskeyOnInternalQueue:toSavedAccountWithPassword:]
+ GCC_except_table422
+ GCC_except_table492
+ GCC_except_table499
+ _WBSMTESafeComparePointers
+ _WBSOSLogSearchAttachments
+ _WBSOSLogSearchAttachments.log
+ _WBSOSLogSearchAttachments.onceToken
+ ___54+[WBSFeatureAvailability isCameraInSearchFieldEnabled]_block_invoke
+ ___58+[WBSFeatureAvailability isSearchAttachmentsButtonEnabled]_block_invoke
+ ___81-[WBSSavedAccountStore _mergeSavedAccountWithPasskey:toSavedAccountWithPassword:]_block_invoke
+ ___99-[WBSSavedAccountStore _mergeSavedAccountWithPasskey:toSavedAccountWithPassword:completionHandler:]_block_invoke
+ ___WBSOSLogSearchAttachments_block_invoke
+ ___swift_closure_destructor.35Tm
+ ___swift_closure_destructor.44Tm
+ _isCameraInSearchFieldEnabled.isCameraInSearchFieldEnabled
+ _isCameraInSearchFieldEnabled.onceToken
+ _isSearchAttachmentsButtonEnabled.isSearchAttachmentsButtonEnabled
+ _isSearchAttachmentsButtonEnabled.onceToken
+ _objc_msgSend$_mergeSavedAccountWithPasskey:toSavedAccountWithPassword:completionHandler:
+ _objc_msgSend$_mergeSavedAccountWithPasskeyOnInternalQueue:toSavedAccountWithPassword:
+ _objc_msgSend$isMultilineSearchFieldEnabled
- GCC_except_table374
- GCC_except_table408
- GCC_except_table417
- GCC_except_table482
- GCC_except_table494
- ___swift_closure_destructor.32Tm
- ___swift_closure_destructor.41Tm
- _objc_msgSend$_mergeSavedAccountWithPasskey:toSavedAccountWithPassword:
CStrings:
+ "EnableCameraInSearchField"
+ "EnableSearchAttachmentsButton"
+ "SearchAttachments"
```
