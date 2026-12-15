## IMDPersistence

> `/System/iOSSupport/System/Library/PrivateFrameworks/IMDPersistence.framework/Versions/A/IMDPersistence`

```diff

-1491.300.74.1.3
-  __TEXT.__text: 0x2f20b4
-  __TEXT.__objc_methlist: 0xa99c
-  __TEXT.__const: 0xc2a8
-  __TEXT.__cstring: 0x5ef14
-  __TEXT.__oslogstring: 0x3c0d4
+1491.400.2.0.0
+  __TEXT.__text: 0x2f3534
+  __TEXT.__objc_methlist: 0xa9b4
+  __TEXT.__const: 0xc308
+  __TEXT.__cstring: 0x5f464
+  __TEXT.__oslogstring: 0x3c144
   __TEXT.__gcc_except_tab: 0xc590
   __TEXT.__ustring: 0x434
   __TEXT.__dlopen_cstrs: 0x21a
-  __TEXT.__swift5_typeref: 0x524e
-  __TEXT.__swift5_capture: 0x1f9c
-  __TEXT.__constg_swiftt: 0x5970
+  __TEXT.__swift5_typeref: 0x5254
+  __TEXT.__swift5_capture: 0x1fac
+  __TEXT.__constg_swiftt: 0x598c
   __TEXT.__swift5_builtin: 0x348
-  __TEXT.__swift5_reflstr: 0x38b9
-  __TEXT.__swift5_fieldmd: 0x36d0
+  __TEXT.__swift5_reflstr: 0x38c9
+  __TEXT.__swift5_fieldmd: 0x3704
   __TEXT.__swift5_assocty: 0x770
-  __TEXT.__swift5_proto: 0x4bc
-  __TEXT.__swift5_types: 0x390
+  __TEXT.__swift5_proto: 0x4c0
+  __TEXT.__swift5_types: 0x394
   __TEXT.__swift5_protos: 0x4c
   __TEXT.__swift_as_entry: 0x160
   __TEXT.__swift_as_ret: 0x180
   __TEXT.__swift_as_cont: 0x328
   __TEXT.__swift5_mpenum: 0x44
   __TEXT.__swift5_types2: 0x4
-  __TEXT.__unwind_info: 0xd678
-  __TEXT.__eh_frame: 0x99fc
+  __TEXT.__unwind_info: 0xd6a8
+  __TEXT.__eh_frame: 0x9a6c
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_catlist: 0x40
   __DATA_CONST.__objc_protolist: 0x350
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6c20
+  __DATA_CONST.__objc_selrefs: 0x6c28
   __DATA_CONST.__objc_protorefs: 0x140
   __DATA_CONST.__objc_superrefs: 0x238
   __DATA_CONST.__objc_arraydata: 0x2c0
   __DATA_CONST.__got: 0x1c00
-  __AUTH_CONST.__const: 0xe430
+  __AUTH_CONST.__const: 0xe4e8
   __AUTH_CONST.__cfstring: 0x13060
   __AUTH_CONST.__objc_const: 0x14700
   __AUTH_CONST.__objc_intobj: 0x168

   __AUTH.__data: 0x1b98
   __DATA.__objc_ivar: 0x580
   __DATA.__data: 0x3ab8
-  __DATA.__bss: 0x5e58
+  __DATA.__bss: 0x5e48
   __DATA.__common: 0x1f8
   __DATA_DIRTY.__objc_data: 0x2ff0
   __DATA_DIRTY.__data: 0x6720

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 13843
+  Functions: 13854
   Symbols:   2872
-  CStrings:  7523
+  CStrings:  7534
 
CStrings:
+ "CREATE TEMP TABLE affected_group_chats (chat_id INTEGER PRIMARY KEY)"
+ "DROP TABLE IF EXISTS temp.affected_group_chats"
+ "Failed to refresh cached room names for chat %s: %@"
+ "GroupChatRoomName"
+ "INSERT INTO temp.affected_group_chats (chat_id) SELECT c.ROWID FROM chat c WHERE c.style = 43 AND LENGTH(c.chat_identifier) > 0 AND c.room_name IS NOT c.chat_identifier"
+ "Remapping room_name for %ld group chats"
+ "SELECT COUNT(*) FROM temp.affected_group_chats"
+ "UPDATE chat SET room_name = chat_identifier WHERE ROWID IN (SELECT chat_id FROM temp.affected_group_chats)"
+ "UPDATE message\nSET cache_roomnames = (\n    SELECT group_concat(CASE WHEN c.guid IN ( ? ,  ? ) THEN  ?  ELSE c.room_name END)\n    FROM chat c\n    INNER JOIN chat_message_join j ON c.ROWID = j.chat_id\n    WHERE j.message_id = message.ROWID\n)\nWHERE message.ROWID IN (\n    SELECT j.message_id FROM chat_message_join j\n    INNER JOIN chat c ON c.ROWID = j.chat_id\n    WHERE c.guid IN ( ? ,  ? )\n)"
+ "UPDATE message SET cache_roomnames = r.names\nFROM (\n    SELECT j.message_id AS message_id, group_concat(c.room_name) AS names\n    FROM chat_message_join j\n    INNER JOIN chat c ON c.ROWID = j.chat_id\n    WHERE j.message_id IN (SELECT message_id FROM chat_message_join WHERE chat_id IN (SELECT chat_id FROM temp.affected_group_chats))\n    GROUP BY j.message_id\n) r\nWHERE message.ROWID = r.message_id AND message.cache_roomnames IS NOT r.names"
+ "newRoomName"
```
