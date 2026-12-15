## DesktopServicesPriv

> `/System/Library/PrivateFrameworks/DesktopServicesPriv.framework/Versions/A/DesktopServicesPriv`

```diff

-1857.2.10.0.0
-  __TEXT.__text: 0x2310a0
-  __TEXT.__objc_methlist: 0x3f2c
-  __TEXT.__gcc_except_tab: 0x35c70
-  __TEXT.__cstring: 0xa224
+1857.2.11.0.0
+  __TEXT.__text: 0x2319c4
+  __TEXT.__objc_methlist: 0x3f4c
+  __TEXT.__gcc_except_tab: 0x35d84
+  __TEXT.__cstring: 0xa230
   __TEXT.__const: 0x83ba
-  __TEXT.__oslogstring: 0x8ba0
+  __TEXT.__oslogstring: 0x8bda
   __TEXT.__ustring: 0x28
-  __TEXT.__unwind_info: 0x116a0
+  __TEXT.__unwind_info: 0x116c0
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_protolist: 0x90
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x10
-  __DATA_CONST.__objc_selrefs: 0x2708
+  __DATA_CONST.__objc_selrefs: 0x2728
   __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__objc_superrefs: 0x168
   __DATA_CONST.__objc_arraydata: 0x40
   __DATA_CONST.__got: 0xcf0
   __AUTH_CONST.__const: 0xb5f0
-  __AUTH_CONST.__cfstring: 0x4b80
-  __AUTH_CONST.__objc_const: 0x64f0
+  __AUTH_CONST.__cfstring: 0x4ba0
+  __AUTH_CONST.__objc_const: 0x6500
   __AUTH_CONST.__weak_auth_got: 0x28
   __AUTH_CONST.__objc_intobj: 0x120
   __AUTH_CONST.__objc_dictobj: 0x28

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libfakelink.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 9911
-  Symbols:   16758
-  CStrings:  2406
+  Functions: 9915
+  Symbols:   16768
+  CStrings:  2408
 
Symbols:
+ +[FIProviderDomain createTrash:forDomain:]
+ +[FIProviderDomain trashForDomainRoot:create:]
+ -[FIProviderDomain _setTrashURL:]
+ -[FIProviderDomain trashURL]
+ _OBJC_IVAR_$_FIProviderDomain._trashURL
+ __ZNK10TCFURLInfo7SetModeEt
+ __ZZ46+[FIProviderDomain trashForDomainRoot:create:]ENK3$_5clEv
+ __ZZNK5TNode9TrashPathEbEN3$_0D1Ev
+ _objc_msgSend$_setTrashURL:
+ _objc_msgSend$createDirectoryAtURL:withIntermediateDirectories:attributes:error:
+ _objc_msgSend$createTrash:forDomain:
+ _objc_msgSend$isUSBDomain
+ _objc_msgSend$trashForDomainRoot:create:
- -[FIProviderDomain updateRootURLIfDetached]
- _OBJC_IVAR_$_FIProviderDomain._cachedSyncsTrash
- __ZNK7TFSInfo13GetFPProviderEv
CStrings:
+ ".Trashes/%@"
+ "Failed to create the trash: %{public}@, error: %{public}@"
```
