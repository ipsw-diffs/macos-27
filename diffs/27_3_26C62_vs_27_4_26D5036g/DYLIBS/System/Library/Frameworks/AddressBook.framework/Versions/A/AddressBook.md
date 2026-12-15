## AddressBook

> `/System/Library/Frameworks/AddressBook.framework/Versions/A/AddressBook`

```diff

-2768.300.51.0.0
-  __TEXT.__text: 0xfae60
-  __TEXT.__objc_methlist: 0x17e9c
+2768.400.11.0.0
+  __TEXT.__text: 0xfb278
+  __TEXT.__objc_methlist: 0x17ee4
   __TEXT.__const: 0x348
   __TEXT.__gcc_except_tab: 0x172c
-  __TEXT.__cstring: 0x9bdb
+  __TEXT.__cstring: 0x9be8
   __TEXT.__ustring: 0x466
   __TEXT.__dlopen_cstrs: 0xdbe
-  __TEXT.__oslogstring: 0xae8
-  __TEXT.__unwind_info: 0x6b50
+  __TEXT.__oslogstring: 0xb98
+  __TEXT.__unwind_info: 0x6b78
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_catlist: 0xb8
   __DATA_CONST.__objc_protolist: 0x308
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xbf08
+  __DATA_CONST.__objc_selrefs: 0xbf20
   __DATA_CONST.__objc_protorefs: 0x40
-  __DATA_CONST.__objc_superrefs: 0x9a0
+  __DATA_CONST.__objc_superrefs: 0x9a8
   __DATA_CONST.__objc_arraydata: 0x150
   __DATA_CONST.__got: 0x1c18
-  __AUTH_CONST.__const: 0x4420
+  __AUTH_CONST.__const: 0x4460
   __AUTH_CONST.__cfstring: 0x8e80
-  __AUTH_CONST.__objc_const: 0x25468
+  __AUTH_CONST.__objc_const: 0x254a8
   __AUTH_CONST.__objc_intobj: 0x210
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_arrayobj: 0x48
   __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH_CONST.__auth_got: 0x580
   __AUTH.__objc_data: 0x7b20
-  __AUTH.__data: 0x120
-  __DATA.__objc_ivar: 0x1450
+  __AUTH.__data: 0x128
+  __DATA.__objc_ivar: 0x1454
   __DATA.__data: 0x2418
-  __DATA.__bss: 0x1278
+  __DATA.__bss: 0x1290
   __DATA_DIRTY.__objc_data: 0x1b80
   __DATA_DIRTY.__data: 0x190
-  __DATA_DIRTY.__bss: 0x280
+  __DATA_DIRTY.__bss: 0x290
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/CoreData.framework/Versions/A/CoreData
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libDiagnosticMessagesClient.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 8158
-  Symbols:   19155
-  CStrings:  1658
+  Functions: 8171
+  Symbols:   19172
+  CStrings:  1661
 
Symbols:
+ +[ABPersonViewAPIAdapter log]
+ -[ABPersonViewAPIAdapter .cxx_destruct]
+ -[ABPersonViewAPIAdapter forwardInvocation:]
+ -[ABPersonViewAPIAdapter sentContact]
+ -[ABPersonViewAPIAdapter setSentContact:]
+ _CNContactUpdatesReflectorFunction
+ _OBJC_IVAR_$_ABPersonViewAPIAdapter._sentContact
+ __OBJC_$_CLASS_METHODS_ABPersonViewAPIAdapter
+ __OBJC_$_INSTANCE_VARIABLES_ABPersonViewAPIAdapter
+ __OBJC_$_PROP_LIST_ABPersonViewAPIAdapter
+ ___29+[ABPersonViewAPIAdapter log]_block_invoke
+ _classCNContactUpdatesReflector
+ _getCNContactUpdatesReflectorClass
+ _initCNContactUpdatesReflector
+ _objc_msgSend$reflectUpdatesFromContact:toContact:onPersonInAddressBook:
+ _objc_msgSend$sentContact
+ _objc_msgSend$setSentContact:
CStrings:
+ "ABPersonView"
+ "ABPersonView read-back skipped: returned contact identifier does not match the one sent"
+ "ABPersonView read-back: precise diff unavailable, falling back to whole-contact reflect"
```
