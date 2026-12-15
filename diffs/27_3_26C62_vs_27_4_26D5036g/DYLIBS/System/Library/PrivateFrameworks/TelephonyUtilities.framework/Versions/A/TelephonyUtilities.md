## TelephonyUtilities

> `/System/Library/PrivateFrameworks/TelephonyUtilities.framework/Versions/A/TelephonyUtilities`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`

```diff

-1626.300.62.0.0
-  __TEXT.__text: 0x1ba360
-  __TEXT.__objc_methlist: 0x1bcf8
+1626.400.1.0.0
+  __TEXT.__text: 0x1ba6d0
+  __TEXT.__objc_methlist: 0x1bd30
   __TEXT.__cstring: 0x12cd6
   __TEXT.__const: 0x4b8c
   __TEXT.__oslogstring: 0x13c24

   __TEXT.__swift_as_cont: 0x1cc
   __TEXT.__swift5_protos: 0x14
   __TEXT.__swift5_mpenum: 0x8
-  __TEXT.__unwind_info: 0x91f8
+  __TEXT.__unwind_info: 0x9208
   __TEXT.__eh_frame: 0x2f90
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __DATA_CONST.__objc_catlist: 0xc0
   __DATA_CONST.__objc_protolist: 0x428
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xb818
+  __DATA_CONST.__objc_selrefs: 0xb830
   __DATA_CONST.__objc_protorefs: 0x110
   __DATA_CONST.__objc_superrefs: 0x708
   __DATA_CONST.__objc_arraydata: 0xaf8
   __DATA_CONST.__got: 0x1060
   __AUTH_CONST.__const: 0x6948
   __AUTH_CONST.__cfstring: 0x128a0
-  __AUTH_CONST.__objc_const: 0x2ba10
+  __AUTH_CONST.__objc_const: 0x2ba40
   __AUTH_CONST.__objc_intobj: 0x318
   __AUTH_CONST.__objc_doubleobj: 0x40
   __AUTH_CONST.__objc_arrayobj: 0x318
   __AUTH_CONST.__auth_got: 0x1378
   __AUTH.__objc_data: 0x2600
   __AUTH.__data: 0xd08
-  __DATA.__objc_ivar: 0x1960
+  __DATA.__objc_ivar: 0x1964
   __DATA.__data: 0x3fc0
   __DATA.__bss: 0x7ab0
   __DATA.__common: 0xb0

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 11894
-  Symbols:   20400
+  Functions: 11899
+  Symbols:   20408
   CStrings:  4495
 
Symbols:
+ +[TUJoinConversationRequest conversationGroupUUIDFromURLComponents:]
+ -[TUJoinConversationRequest conversationGroupUUIDQueryItem]
+ -[TUJoinConversationRequest conversationGroupUUID]
+ -[TUJoinConversationRequest setConversationGroupUUID:]
+ -[TUSimulatedConversationController createIncomingConversationWithHandles:video:]
+ -[TUSimulatedConversationControllerXPCClient createIncomingConversationWithHandles:video:]
+ _OBJC_IVAR_$_TUJoinConversationRequest._conversationGroupUUID
+ ___90-[TUSimulatedConversationControllerXPCClient createIncomingConversationWithHandles:video:]_block_invoke
+ _objc_msgSend$conversationGroupUUIDFromURLComponents:
+ _objc_msgSend$conversationGroupUUIDQueryItem
+ _objc_msgSend$createIncomingConversationWithHandles:video:
- -[TUSimulatedConversationControllerXPCClient createIncomingConversationWithHandles:]
- ___84-[TUSimulatedConversationControllerXPCClient createIncomingConversationWithHandles:]_block_invoke
- _objc_msgSend$createIncomingConversationWithHandles:
```
