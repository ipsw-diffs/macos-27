## BootabilityBrain

> `/System/Library/PrivateFrameworks/Bootability.framework/Versions/A/Frameworks/BootabilityBrain.framework/Versions/A/BootabilityBrain`

```diff

 88.40.2.0.0
-  __TEXT.__text: 0x1f12a8
+  __TEXT.__text: 0x1f1628
   __TEXT.__objc_methlist: 0x3b8c
   __TEXT.__const: 0x8e548
   __TEXT.__oslogstring: 0x81f7
-  __TEXT.__cstring: 0x3bfe2
-  __TEXT.__gcc_except_tab: 0x49dc
+  __TEXT.__cstring: 0x3c091
+  __TEXT.__gcc_except_tab: 0x4a48
   __TEXT.__unwind_info: 0x72d0
   __TEXT.__eh_frame: 0x3fc
   __TEXT.__objc_stubs: 0x0

   - /usr/lib/libz.1.dylib
   Functions: 8578
   Symbols:   11186
-  CStrings:  8306
+  CStrings:  8309
 
Functions:
~ __ZN17ACFUDataContainer14copyDirectDataEjm : 1452 -> 1908
~ __ZN12ACFUFTABFile15copyFWRefByNameERKNSt3__112basic_stringIcNS0_11char_traitsIcEENS0_9allocatorIcEEEEjj : 1188 -> 1584
~ _Shift : 332 -> 376
~ _lzfse_decode_lmd : 700 -> 704
~ _smb_lz77_encode_buffer : 900 -> 896
CStrings:
+ "%s::%s: length out of range\n"
+ "%s::%s: requested range (offset %u length %u) is outside tag data (size %zu)\n"
+ "%s::%s: requested range (offset %u length %u) is outside tag size %u\n"
+ "23:34:44"
+ "Dec  4 2026"
+ "Helsinki_Restore_Host-58.3.1"
- "20:57:49"
- "Helsinki_Restore_Host-58.2.3.1"
- "Nov 14 2026"
```
