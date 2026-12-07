## iMessage

> `/System/Library/Messages/PlugIns/iMessage.imservice/Contents/MacOS/iMessage`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-1491.300.74.1.2
-  __TEXT.__text: 0x12b8b4
+1491.300.74.1.3
+  __TEXT.__text: 0x12b900
   __TEXT.__auth_stubs: 0x2360
-  __TEXT.__objc_stubs: 0xf740
-  __TEXT.__objc_methlist: 0x38a8
+  __TEXT.__objc_stubs: 0xf720
+  __TEXT.__objc_methlist: 0x38a0
   __TEXT.__const: 0x1688
-  __TEXT.__gcc_except_tab: 0x973c
+  __TEXT.__gcc_except_tab: 0x9730
   __TEXT.__cstring: 0x43a9
-  __TEXT.__oslogstring: 0x1c97b
+  __TEXT.__oslogstring: 0x1ca0b
   __TEXT.__objc_classname: 0x9af
-  __TEXT.__objc_methname: 0x16b5f
+  __TEXT.__objc_methname: 0x16aaf
   __TEXT.__objc_methtype: 0x3b58
   __TEXT.__ustring: 0x4
   __TEXT.__swift5_typeref: 0xf86

   __TEXT.__swift5_builtin: 0x78
   __TEXT.__swift5_mpenum: 0x38
   __TEXT.__swift5_protos: 0x8
-  __TEXT.__unwind_info: 0x3780
+  __TEXT.__unwind_info: 0x3770
   __TEXT.__eh_frame: 0x1e48
   __DATA_CONST.__const: 0x5c80
   __DATA_CONST.__cfstring: 0x3e00

   __DATA_CONST.__objc_arrayobj: 0x60
   __DATA_CONST.__objc_doubleobj: 0x20
   __DATA_CONST.__auth_got: 0x11c0
-  __DATA_CONST.__got: 0x1340
+  __DATA_CONST.__got: 0x1348
   __DATA_CONST.__auth_ptr: 0x3d8
   __DATA.__objc_const: 0x4d90
-  __DATA.__objc_selrefs: 0x45d0
+  __DATA.__objc_selrefs: 0x45c8
   __DATA.__objc_ivar: 0x29c
   __DATA.__objc_data: 0x1138
   __DATA.__data: 0x12f0

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 2853
-  Symbols:   918
+  Functions: 2852
+  Symbols:   919
   CStrings:  5586
 
Symbols:
+ _OBJC_CLASS_$_IMDIDSIDCanonicalizationRule
CStrings:
+ "Dropping group message payload of type %@ because its sender %@ is not in its from participants: %@"
+ "Dropping message because its sender %@ is not in its participant list. participants: %@"
+ "isSender:listedInParticipants:"
- "_setReplyToGUIDForMessage:messageDictionary:"
- "bestCandidateGroupChatWithFromIdentifier:toIdentifier:displayName:participants:updatingToLatestiMessageGroupID:sortedIdentifiers:serviceName:shouldUpdateExistingGroupID:"
- "setReplyToMessageGUID: %@ for message: %@"
```
