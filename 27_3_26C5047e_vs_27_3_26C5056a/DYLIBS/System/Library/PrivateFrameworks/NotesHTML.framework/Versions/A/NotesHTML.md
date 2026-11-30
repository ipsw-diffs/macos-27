## NotesHTML

> `/System/Library/PrivateFrameworks/NotesHTML.framework/Versions/A/NotesHTML`

```diff

-3195.61.10.0.0
-  __TEXT.__text: 0xc7e40
-  __TEXT.__objc_methlist: 0xe4d8
+3195.61.11.0.0
+  __TEXT.__text: 0xc7ee4
+  __TEXT.__objc_methlist: 0xe4e8
   __TEXT.__const: 0x6ba
-  __TEXT.__gcc_except_tab: 0x4a8c
-  __TEXT.__cstring: 0xe16d
+  __TEXT.__gcc_except_tab: 0x4a78
+  __TEXT.__cstring: 0xe1c0
   __TEXT.__oslogstring: 0x137
   __TEXT.__unwind_info: 0x3f28
   __TEXT.__objc_stubs: 0x0

   __DATA_CONST.__objc_catlist: 0x98
   __DATA_CONST.__objc_protolist: 0x140
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x71d0
+  __DATA_CONST.__objc_selrefs: 0x71d8
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x4f8
   __DATA_CONST.__objc_arraydata: 0x190
   __DATA_CONST.__got: 0xe60
   __AUTH_CONST.__const: 0x14e0
-  __AUTH_CONST.__cfstring: 0xfd60
+  __AUTH_CONST.__cfstring: 0xfd80
   __AUTH_CONST.__objc_const: 0x15d38
   __AUTH_CONST.__objc_intobj: 0x198
   __AUTH_CONST.__objc_arrayobj: 0x150

   - /usr/lib/libicucore.A.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsasl2.2.dylib
-  Functions: 4472
-  Symbols:   11469
-  CStrings:  2469
+  Functions: 4473
+  Symbols:   11471
+  CStrings:  2470
 
Symbols:
+ -[ICNFIMAPClientOperationQueue suspendOperationClearingIfStale]
+ _objc_msgSend$suspendOperationClearingIfStale
Functions:
~ -[ICNFIMAPGateway _finishQueueIdlingAndSuspend:] : 348 -> 264
~ -[ICNFIMAPClientOperationQueue addClientOperation:outUpdatedOperation:] : 2352 -> 2392
+ -[ICNFIMAPClientOperationQueue suspendOperationClearingIfStale]
CStrings:
+ "[IMAP] Dropping stale suspend operation %@; the queue will not be suspended for it"
```
