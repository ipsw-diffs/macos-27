## SafariCore

> `/System/Library/PrivateFrameworks/SafariCore.framework/Versions/A/SafariCore`

```diff

-626.1.17.11.5
-  __TEXT.__text: 0x2319e0
-  __TEXT.__objc_methlist: 0xdf64
+626.1.17.11.6
+  __TEXT.__text: 0x23219c
+  __TEXT.__objc_methlist: 0xdfa4
   __TEXT.__const: 0x8d14
-  __TEXT.__gcc_except_tab: 0x82b0
+  __TEXT.__gcc_except_tab: 0x8384
   __TEXT.__cstring: 0x1a56b
   __TEXT.__ustring: 0x1dd8
   __TEXT.__oslogstring: 0xf3b1

   __TEXT.__swift5_capture: 0x162c
   __TEXT.__swift5_protos: 0x40
   __TEXT.__swift5_mpenum: 0x18
-  __TEXT.__unwind_info: 0xd128
+  __TEXT.__unwind_info: 0xd180
   __TEXT.__eh_frame: 0xbd30
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x2ad0
+  __DATA_CONST.__const: 0x2af0
   __DATA_CONST.__objc_classlist: 0x770
   __DATA_CONST.__objc_catlist: 0x160
   __DATA_CONST.__objc_protolist: 0x208
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x8
-  __DATA_CONST.__objc_selrefs: 0x7d48
+  __DATA_CONST.__objc_selrefs: 0x7d70
   __DATA_CONST.__objc_protorefs: 0xf8
   __DATA_CONST.__objc_superrefs: 0x4c0
   __DATA_CONST.__objc_arraydata: 0x2a98
   __DATA_CONST.__got: 0x1500
-  __AUTH_CONST.__const: 0x10230
+  __AUTH_CONST.__const: 0x10280
   __AUTH_CONST.__cfstring: 0x1bc00
   __AUTH_CONST.__objc_const: 0x175a0
   __AUTH_CONST.__weak_auth_got: 0x18
   __AUTH_CONST.__objc_intobj: 0x930
   __AUTH_CONST.__objc_dictobj: 0x190
   __AUTH_CONST.__objc_arrayobj: 0x588
-  __AUTH_CONST.__auth_got: 0x22c8
+  __AUTH_CONST.__auth_got: 0x2310
   __AUTH.__objc_data: 0xd28
   __AUTH.__data: 0x710
   __DATA.__objc_ivar: 0xd48

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 12664
-  Symbols:   15304
+  Functions: 12674
+  Symbols:   15330
   CStrings:  5615
 
Symbols:
+ -[NSFileManager(SafariNSFileManagerExtras) _safari_getIsSymbolicLink:forItemAtURL:error:]
+ -[NSFileManager(SafariNSFileManagerExtras) _safari_performBlock:onItemsInDirectoryAtURL:isCancelled:error:]
+ -[NSFileManager(SafariNSFileManagerExtras) _safari_removeACLFromItemAtURL:error:]
+ -[NSFileManager(SafariNSFileManagerExtras) safari_removeACLsFromItemsInDirectoryAtURL:isCancelled:error:]
+ -[NSFileManager(SafariNSFileManagerExtras) safari_removeItemAtURLBypassingACL:error:]
+ GCC_except_table100
+ GCC_except_table104
+ GCC_except_table108
+ GCC_except_table72
+ ___105-[NSFileManager(SafariNSFileManagerExtras) safari_removeACLsFromItemsInDirectoryAtURL:isCancelled:error:]_block_invoke
+ ___107-[NSFileManager(SafariNSFileManagerExtras) _safari_performBlock:onItemsInDirectoryAtURL:isCancelled:error:]_block_invoke
+ ___85-[NSFileManager(SafariNSFileManagerExtras) safari_removeItemAtURLBypassingACL:error:]_block_invoke
+ ___block_descriptor_32_e27_B24?0"NSURL"8"NSError"16l
+ ___block_descriptor_40_ea8_32r_e27_B24?0"NSURL"8"NSError"16l
+ _acl_free
+ _acl_get_link_np
+ _acl_init
+ _acl_set_fd_np
+ _chmodx_np
+ _filesec_free
+ _filesec_init
+ _filesec_set_property
+ _objc_msgSend$_safari_getIsSymbolicLink:forItemAtURL:error:
+ _objc_msgSend$_safari_performBlock:onItemsInDirectoryAtURL:isCancelled:error:
+ _objc_msgSend$_safari_removeACLFromItemAtURL:error:
+ _readlink
```
