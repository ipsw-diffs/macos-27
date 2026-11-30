## ClassroomKit

> `/System/Library/PrivateFrameworks/ClassroomKit.framework/Versions/A/ClassroomKit`

```diff

-148.60.6.0.0
-  __TEXT.__text: 0xbd980
-  __TEXT.__objc_methlist: 0x1344c
+148.61.1.0.0
+  __TEXT.__text: 0xbdd24
+  __TEXT.__objc_methlist: 0x134c4
   __TEXT.__const: 0x1a0
-  __TEXT.__cstring: 0x8fd9
+  __TEXT.__cstring: 0x9022
   __TEXT.__oslogstring: 0x505b
   __TEXT.__gcc_except_tab: 0x718
   __TEXT.__ustring: 0x37e

   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0xeb8
+  __DATA_CONST.__const: 0xec0
   __DATA_CONST.__objc_classlist: 0xf58
   __DATA_CONST.__objc_catlist: 0xd0
   __DATA_CONST.__objc_protolist: 0x460
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x7158
+  __DATA_CONST.__objc_selrefs: 0x7178
   __DATA_CONST.__objc_protorefs: 0x80
   __DATA_CONST.__objc_superrefs: 0xc30
   __DATA_CONST.__objc_arraydata: 0x2a0
   __DATA_CONST.__got: 0x1298
   __AUTH_CONST.__const: 0x38b0
-  __AUTH_CONST.__cfstring: 0x9440
-  __AUTH_CONST.__objc_const: 0x27668
+  __AUTH_CONST.__cfstring: 0x9480
+  __AUTH_CONST.__objc_const: 0x27768
   __AUTH_CONST.__objc_dictobj: 0x398
   __AUTH_CONST.__objc_intobj: 0x318
   __AUTH_CONST.__objc_arrayobj: 0x48
   __AUTH_CONST.__auth_got: 0x748
   __AUTH.__objc_data: 0x6cc0
-  __DATA.__objc_ivar: 0x12a4
+  __DATA.__objc_ivar: 0x12b8
   __DATA.__data: 0x34b0
   __DATA.__bss: 0x180
   __DATA_DIRTY.__objc_data: 0x2cb0

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libarchive.2.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 6606
-  Symbols:   15393
-  CStrings:  1724
+  Functions: 6616
+  Symbols:   15412
+  CStrings:  1726
 
Symbols:
+ -[CRKDevice appLockedApplications]
+ -[CRKDevice setAppLockedApplications:]
+ -[CRKGuidedBrowsingRequest addsToExistingAppLock]
+ -[CRKGuidedBrowsingRequest setAddsToExistingAppLock:]
+ -[CRKOpenAppRequest addsToExistingAppLock]
+ -[CRKOpenAppRequest setAddsToExistingAppLock:]
+ -[CRKOpenURLRequest addsToExistingAppLock]
+ -[CRKOpenURLRequest setAddsToExistingAppLock:]
+ -[CRKStartAppLockRequest addsToExistingAppLock]
+ -[CRKStartAppLockRequest setAddsToExistingAppLock:]
+ _CRKDeviceAppLockedApplicationsKey
+ _OBJC_IVAR_$_CRKDevice._appLockedApplications
+ _OBJC_IVAR_$_CRKGuidedBrowsingRequest._addsToExistingAppLock
+ _OBJC_IVAR_$_CRKOpenAppRequest._addsToExistingAppLock
+ _OBJC_IVAR_$_CRKOpenURLRequest._addsToExistingAppLock
+ _OBJC_IVAR_$_CRKStartAppLockRequest._addsToExistingAppLock
+ _objc_msgSend$addsToExistingAppLock
+ _objc_msgSend$appLockedApplications
+ _objc_msgSend$setAppLockedApplications:
CStrings:
+ "<%@: %p { configuration = %@, lockInApp = %@, addsToExistingAppLock = %@ }>"
+ "addsToExistingAppLock"
+ "appLockedApplications"
- "<%@: %p { configuration = %@, lockInApp = %@ }>"
```
