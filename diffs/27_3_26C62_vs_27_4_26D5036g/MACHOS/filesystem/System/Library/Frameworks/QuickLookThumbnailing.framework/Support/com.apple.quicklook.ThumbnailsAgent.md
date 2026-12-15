## com.apple.quicklook.ThumbnailsAgent

> `/System/Library/Frameworks/QuickLookThumbnailing.framework/Support/com.apple.quicklook.ThumbnailsAgent`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-218.3.2.0.0
-  __TEXT.__text: 0x18ec
+218.4.1.0.0
+  __TEXT.__text: 0x19ec
   __TEXT.__auth_stubs: 0x2c0
-  __TEXT.__objc_stubs: 0x760
+  __TEXT.__objc_stubs: 0x800
   __TEXT.__objc_methlist: 0x394
   __TEXT.__const: 0x80
   __TEXT.__objc_classname: 0x65
-  __TEXT.__objc_methname: 0xbdd
+  __TEXT.__objc_methname: 0xc8b
   __TEXT.__objc_methtype: 0x475
   __TEXT.__cstring: 0x104
-  __TEXT.__oslogstring: 0xcb
+  __TEXT.__oslogstring: 0xf7
   __TEXT.__gcc_except_tab: 0x34
   __TEXT.__unwind_info: 0x110
   __DATA_CONST.__const: 0x60

   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_superrefs: 0x8
   __DATA_CONST.__auth_got: 0x170
-  __DATA_CONST.__got: 0xc8
+  __DATA_CONST.__got: 0xd0
   __DATA.__objc_const: 0x458
-  __DATA.__objc_selrefs: 0x310
+  __DATA.__objc_selrefs: 0x338
   __DATA.__objc_ivar: 0x18
   __DATA.__objc_data: 0xa0
   __DATA.__data: 0x120

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   Functions: 51
-  Symbols:   77
-  CStrings:  183
+  Symbols:   78
+  CStrings:  189
 
Symbols:
+ _OBJC_CLASS_$_QLThumbnailGenerator
Functions:
~ sub_100001cb4 : 592 -> 848
CStrings:
+ "Rejecting thumbnail request from pid %d: %@"
+ "errorWithCode:request:additionalUserInfo:"
+ "failedToGenerateThumbnailOfType:forRequestWithUUID:error:"
+ "isAuthorizedForClientWithAuditToken:"
+ "requestedMostRepresentativeType"
+ "uuid"
```
