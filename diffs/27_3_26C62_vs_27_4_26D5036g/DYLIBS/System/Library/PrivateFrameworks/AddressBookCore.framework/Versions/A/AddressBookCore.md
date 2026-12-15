## AddressBookCore

> `/System/Library/PrivateFrameworks/AddressBookCore.framework/Versions/A/AddressBookCore`

```diff

-2768.300.51.0.0
-  __TEXT.__text: 0xe2998
+2768.400.11.0.0
+  __TEXT.__text: 0xe2cbc
   __TEXT.__objc_methlist: 0x12c3c
   __TEXT.__const: 0x1e4
   __TEXT.__cstring: 0xcd74
-  __TEXT.__gcc_except_tab: 0x4000
-  __TEXT.__oslogstring: 0x5e72
+  __TEXT.__gcc_except_tab: 0x4020
+  __TEXT.__oslogstring: 0x5fbf
   __TEXT.__dlopen_cstrs: 0x239
-  __TEXT.__unwind_info: 0x6d68
+  __TEXT.__unwind_info: 0x6d90
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_superrefs: 0x698
   __DATA_CONST.__objc_arraydata: 0x148
   __DATA_CONST.__got: 0x1828
-  __AUTH_CONST.__const: 0x5c10
+  __AUTH_CONST.__const: 0x5c50
   __AUTH_CONST.__cfstring: 0xe400
   __AUTH_CONST.__objc_const: 0x1a028
   __AUTH_CONST.__objc_arrayobj: 0xc0

   __DATA.__objc_ivar: 0xb8c
   __DATA.__data: 0x1b00
   __DATA.__crash_info: 0x148
-  __DATA.__bss: 0xc78
+  __DATA.__bss: 0xca8
   __DATA_DIRTY.__objc_data: 0x15e0
   __DATA_DIRTY.__data: 0x58
-  __DATA_DIRTY.__bss: 0x408
+  __DATA_DIRTY.__bss: 0x3f8
   __DATA_DIRTY.__common: 0x8
   - /System/Library/Frameworks/Contacts.framework/Versions/A/Contacts
   - /System/Library/Frameworks/CoreData.framework/Versions/A/CoreData

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libicucore.A.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 7354
-  Symbols:   16742
-  CStrings:  2624
+  Functions: 7360
+  Symbols:   16748
+  CStrings:  2627
 
Symbols:
+ _ABInfoLog.log
+ _ABInfoLog.onceToken
+ _ABInfoShouldReportMissingInfoForAccount.onceToken
+ _ABInfoShouldReportMissingInfoForAccount.reportedAccounts
+ ___ABInfoLog_block_invoke
+ ___ABInfoShouldReportMissingInfoForAccount_block_invoke
+ _accountsDidChangePriv:.cn_once_object_63
+ _accountsDidChangePriv:.cn_once_token_63
+ _calPersistanceNotification:userInfo:.ab_once_object_93
+ _calPersistanceNotification:userInfo:.ab_once_token_93
- _accountsDidChangePriv:.cn_once_object_61
- _accountsDidChangePriv:.cn_once_token_61
- _calPersistanceNotification:userInfo:.ab_once_object_91
- _calPersistanceNotification:userInfo:.ab_once_token_91
CStrings:
+ "Could not get an ABInfo for account %{public}@, store %@; its writes are dropped until one exists (reported once per process)"
+ "Not setting the Me card to %{public}@: no ABInfo for account %{public}@; the current Me card is kept"
+ "Not setting the Me card: the person could not be added to account %{public}@; the current Me card is kept"
```
