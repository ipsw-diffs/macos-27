## IMDPersistence

> `/System/Library/PrivateFrameworks/IMDPersistence.framework/Versions/A/IMDPersistence`

```diff

-1491.300.74.1.3
-  __TEXT.__text: 0x3091d8
-  __TEXT.__objc_methlist: 0xaf4c
-  __TEXT.__const: 0xc354
+1491.400.2.0.0
+  __TEXT.__text: 0x30a6cc
+  __TEXT.__objc_methlist: 0xaf64
+  __TEXT.__const: 0xc3b4
   __TEXT.__gcc_except_tab: 0xc830
-  __TEXT.__oslogstring: 0x3bf2b
-  __TEXT.__cstring: 0x5fffb
+  __TEXT.__oslogstring: 0x3bf9b
+  __TEXT.__cstring: 0x6053b
   __TEXT.__ustring: 0x434
   __TEXT.__dlopen_cstrs: 0x270
-  __TEXT.__swift5_typeref: 0x524e
-  __TEXT.__constg_swiftt: 0x5970
+  __TEXT.__swift5_typeref: 0x5254
+  __TEXT.__constg_swiftt: 0x598c
   __TEXT.__swift5_builtin: 0x348
-  __TEXT.__swift5_reflstr: 0x38ba
-  __TEXT.__swift5_fieldmd: 0x36d0
+  __TEXT.__swift5_reflstr: 0x38ca
+  __TEXT.__swift5_fieldmd: 0x3704
   __TEXT.__swift5_assocty: 0x770
-  __TEXT.__swift5_capture: 0x1f9c
+  __TEXT.__swift5_capture: 0x1fac
   __TEXT.__swift5_mpenum: 0x44
-  __TEXT.__swift5_proto: 0x4bc
-  __TEXT.__swift5_types: 0x390
+  __TEXT.__swift5_proto: 0x4c0
+  __TEXT.__swift5_types: 0x394
   __TEXT.__swift5_protos: 0x4c
   __TEXT.__swift_as_entry: 0x160
   __TEXT.__swift_as_ret: 0x180
   __TEXT.__swift_as_cont: 0x328
   __TEXT.__swift5_types2: 0x4
-  __TEXT.__unwind_info: 0xd8e8
-  __TEXT.__eh_frame: 0x99f0
+  __TEXT.__unwind_info: 0xd910
+  __TEXT.__eh_frame: 0x9a60
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_catlist: 0x40
   __DATA_CONST.__objc_protolist: 0x350
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6f30
+  __DATA_CONST.__objc_selrefs: 0x6f38
   __DATA_CONST.__objc_protorefs: 0x140
   __DATA_CONST.__objc_superrefs: 0x268
   __DATA_CONST.__objc_arraydata: 0x2c0
   __DATA_CONST.__got: 0x1cb0
-  __AUTH_CONST.__const: 0x12260
+  __AUTH_CONST.__const: 0x12318
   __AUTH_CONST.__cfstring: 0x13c00
   __AUTH_CONST.__objc_const: 0x15458
   __AUTH_CONST.__objc_intobj: 0x168

   __AUTH.__data: 0x1bb0
   __DATA.__objc_ivar: 0x628
   __DATA.__data: 0x3a48
-  __DATA.__bss: 0x5f00
+  __DATA.__bss: 0x5ef0
   __DATA.__common: 0x1f8
   __DATA_DIRTY.__objc_data: 0x3090
   __DATA_DIRTY.__data: 0x67b0

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 14092
+  Functions: 14103
   Symbols:   2879
-  CStrings:  7618
+  CStrings:  7629
 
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
