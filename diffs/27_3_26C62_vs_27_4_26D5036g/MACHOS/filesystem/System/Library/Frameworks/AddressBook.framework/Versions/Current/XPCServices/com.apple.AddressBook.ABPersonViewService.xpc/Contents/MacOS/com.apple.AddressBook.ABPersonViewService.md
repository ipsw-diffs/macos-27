## com.apple.AddressBook.ABPersonViewService

> `/System/Library/Frameworks/AddressBook.framework/Versions/Current/XPCServices/com.apple.AddressBook.ABPersonViewService.xpc/Contents/MacOS/com.apple.AddressBook.ABPersonViewService`

### Sections with Same Size but Changed Content

- `__TEXT.__gcc_except_tab`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA.__data`

```diff

-2768.300.51.0.0
-  __TEXT.__text: 0x940
-  __TEXT.__auth_stubs: 0x160
-  __TEXT.__objc_stubs: 0x600
-  __TEXT.__objc_methlist: 0x7e4
-  __TEXT.__const: 0x8
-  __TEXT.__cstring: 0xb7
-  __TEXT.__objc_methname: 0x1470
-  __TEXT.__objc_classname: 0x138
-  __TEXT.__objc_methtype: 0x8e6
+2768.400.11.0.0
+  __TEXT.__text: 0x1180
+  __TEXT.__auth_stubs: 0x1f0
+  __TEXT.__objc_stubs: 0x9e0
+  __TEXT.__objc_methlist: 0x88c
+  __TEXT.__const: 0x10
+  __TEXT.__cstring: 0xfa
+  __TEXT.__objc_methname: 0x165c
+  __TEXT.__objc_classname: 0x158
+  __TEXT.__objc_methtype: 0x904
   __TEXT.__gcc_except_tab: 0x28
-  __TEXT.__unwind_info: 0xc8
-  __DATA_CONST.__const: 0x30
+  __TEXT.__oslogstring: 0x97
+  __TEXT.__unwind_info: 0x110
+  __DATA_CONST.__const: 0xa0
   __DATA_CONST.__cfstring: 0xc0
-  __DATA_CONST.__objc_classlist: 0x20
+  __DATA_CONST.__objc_classlist: 0x28
   __DATA_CONST.__objc_protolist: 0x40
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x20
-  __DATA_CONST.__auth_got: 0xc0
-  __DATA_CONST.__got: 0x60
-  __DATA.__objc_const: 0xa70
-  __DATA.__objc_selrefs: 0x5b0
-  __DATA.__objc_ivar: 0x28
-  __DATA.__objc_data: 0x140
+  __DATA_CONST.__auth_got: 0x108
+  __DATA_CONST.__got: 0x80
+  __DATA.__objc_const: 0xb38
+  __DATA.__objc_selrefs: 0x680
+  __DATA.__objc_ivar: 0x2c
+  __DATA.__objc_data: 0x190
   __DATA.__data: 0x300
+  __DATA.__bss: 0x10
   - /System/Library/Frameworks/AddressBook.framework/Versions/A/AddressBook
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
+  - /System/Library/Frameworks/Contacts.framework/Versions/A/Contacts
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/PrivateFrameworks/ContactsFoundation.framework/Versions/A/ContactsFoundation
   - /System/Library/PrivateFrameworks/ViewBridge.framework/Versions/A/ViewBridge
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 33
-  Symbols:   61
-  CStrings:  329
+  Functions: 52
+  Symbols:   77
+  CStrings:  364
 
Symbols:
+ _CNContactImageDataKey
+ _OBJC_CLASS_$_ABPersonViewClientContactFilter
+ _OBJC_CLASS_$_CNContactDiff
+ _OBJC_CLASS_$_CNContactDiffOptions
+ _OBJC_CLASS_$_NSImage
+ _OBJC_METACLASS_$_ABPersonViewClientContactFilter
+ __NSConcreteGlobalBlock
+ __os_log_error_impl
+ __os_log_impl
+ _dispatch_once
+ _objc_autoreleaseReturnValue
+ _objc_claimAutoreleasedReturnValue
+ _objc_retainAutoreleaseReturnValue
+ _objc_setProperty_nonatomic_copy
+ _os_log_create
+ _os_log_type_enabled
CStrings:
+ "@\"CNContact\""
+ "@40@0:8@16@24@32"
+ "ABPersonViewClientContactFilter"
+ "B16@?0@\"<CNContactUpdate>\"8"
+ "Card edits are from an earlier load, returning the host-supplied contact"
+ "Could not compute card edits, returning the host-supplied contact (error %ld)"
+ "T@\"CNContact\",C,N,V_clientContact"
+ "_clientContact"
+ "_cn_filter:"
+ "clientContact"
+ "code"
+ "com.apple.contacts"
+ "contact:sharesSnapshotWithContact:"
+ "contactByApplyingUpdatesToContact:"
+ "contactForClient"
+ "contactForClientContact:displayedContact:editedContact:"
+ "copy"
+ "diffContact:to:options:error:"
+ "editedContact"
+ "identifier"
+ "imageData"
+ "initWithData:"
+ "initWithUpdates:"
+ "isEqualToString:"
+ "isKeyAvailable:"
+ "isUnified"
+ "key"
+ "log"
+ "profilePhotoImageForContact:"
+ "property"
+ "servicePersonView"
+ "setClientContact:"
+ "setIgnoreUnavailableKeys:"
+ "snapshot"
+ "updates"
```
