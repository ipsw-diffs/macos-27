## ContactsUI

> `/System/Library/Frameworks/ContactsUI.framework/Versions/A/ContactsUI`

```diff

-2768.300.51.0.0
-  __TEXT.__text: 0xdc7c8
-  __TEXT.__objc_methlist: 0xe650
-  __TEXT.__cstring: 0x5323
+2768.400.11.0.0
+  __TEXT.__text: 0xdcd20
+  __TEXT.__objc_methlist: 0xe680
+  __TEXT.__cstring: 0x5363
   __TEXT.__const: 0x7a64
   __TEXT.__gcc_except_tab: 0xb00
-  __TEXT.__oslogstring: 0x1c1a
+  __TEXT.__oslogstring: 0x1c5a
   __TEXT.__ustring: 0x5ec
   __TEXT.__dlopen_cstrs: 0x1df
   __TEXT.__constg_swiftt: 0x1be8

   __TEXT.__swift5_capture: 0x948
   __TEXT.__swift5_mpenum: 0x58
   __TEXT.__swift5_protos: 0x4
-  __TEXT.__unwind_info: 0x4e40
+  __TEXT.__unwind_info: 0x4e60
   __TEXT.__eh_frame: 0xd8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0xa58
+  __DATA_CONST.__const: 0xa78
   __DATA_CONST.__objc_classlist: 0x7b0
   __DATA_CONST.__objc_catlist: 0x38
   __DATA_CONST.__objc_protolist: 0x358
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x85c0
+  __DATA_CONST.__objc_selrefs: 0x8608
   __DATA_CONST.__objc_protorefs: 0x78
   __DATA_CONST.__objc_superrefs: 0x4a0
   __DATA_CONST.__objc_arraydata: 0xe0
-  __DATA_CONST.__got: 0x19f0
-  __AUTH_CONST.__const: 0x6820
+  __DATA_CONST.__got: 0x1a00
+  __AUTH_CONST.__const: 0x6860
   __AUTH_CONST.__cfstring: 0x3bc0
   __AUTH_CONST.__objc_const: 0x180b0
   __AUTH_CONST.__objc_arrayobj: 0xa8

   __DATA.__common: 0xa8
   __DATA_DIRTY.__objc_data: 0x1948
   __DATA_DIRTY.__data: 0x88
-  __DATA_DIRTY.__bss: 0x520
+  __DATA_DIRTY.__bss: 0x530
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation
   - /System/Library/Frameworks/AddressBook.framework/Versions/A/AddressBook
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 6672
-  Symbols:   13203
-  CStrings:  912
+  Functions: 6680
+  Symbols:   13220
+  CStrings:  915
 
Symbols:
+ +[CNContactUpdatesReflector diffFromContact:toContact:]
+ +[CNContactUpdatesReflector editedKeysFromDiff:]
+ +[CNContactUpdatesReflector log]
+ +[CNContactUpdatesReflector reflectUpdatesFromContact:toContact:onPersonInAddressBook:]
+ _OBJC_CLASS_$_CNContactDiff
+ _OBJC_CLASS_$_CNContactDiffOptions
+ ___32+[CNContactUpdatesReflector log]_block_invoke
+ ___48+[CNContactUpdatesReflector editedKeysFromDiff:]_block_invoke
+ ___block_descriptor_32_e37_"NSString"16?0"<CNContactUpdate>"8l
+ _objc_msgSend$code
+ _objc_msgSend$contactByApplyingUpdatesToContact:
+ _objc_msgSend$diffContact:to:options:error:
+ _objc_msgSend$diffFromContact:toContact:
+ _objc_msgSend$editedKeysFromDiff:
+ _objc_msgSend$property
+ _objc_msgSend$setIgnoreUnavailableKeys:
+ _objc_msgSend$updates
CStrings:
+ "@\"NSString\"16@?0@\"<CNContactUpdate>\"8"
+ "Could not compute the contact's edits (error %ld)"
+ "contact-updates-reflector"
```
