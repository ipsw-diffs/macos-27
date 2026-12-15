## AppleConvergedFirmwareUpdater

> `/System/Library/PrivateFrameworks/AppleConvergedFirmwareUpdater.framework/Versions/A/AppleConvergedFirmwareUpdater`

```diff

-468.0.0.0.0
-  __TEXT.__text: 0x4a16c
+470.0.0.0.0
+  __TEXT.__text: 0x4a4c8
   __TEXT.__const: 0xe542
-  __TEXT.__gcc_except_tab: 0x3e8c
-  __TEXT.__cstring: 0x8f8c
+  __TEXT.__gcc_except_tab: 0x3f08
+  __TEXT.__cstring: 0x903d
   __TEXT.__unwind_info: 0x1700
   __TEXT.__eh_frame: 0x140
   __TEXT.__objc_stubs: 0x0

   - /usr/lib/libobjc.A.dylib
   Functions: 1303
   Symbols:   1906
-  CStrings:  1008
+  CStrings:  1011
 
Functions:
~ __ZN18ACFUACIPCTransport18processReadCommandEPP12IOACIPCClassPK18acipcBoot_CmdMsg_t : 4004 -> 4000
~ __ZN18ACFUACIPCTransport19processWriteCommandEPP12IOACIPCClassPK18acipcBoot_CmdMsg_t : 2384 -> 2396
~ __ZN17ACFUDataContainer14copyDirectDataEjm : 1452 -> 1908
~ __ZN12ACFUFTABFile15copyFWRefByNameERKNSt3__112basic_stringIcNS0_11char_traitsIcEENS0_9allocatorIcEEEEjj : 1188 -> 1584
CStrings:
+ "%s::%s: length out of range\n"
+ "%s::%s: requested range (offset %u length %u) is outside tag data (size %zu)\n"
+ "%s::%s: requested range (offset %u length %u) is outside tag size %u\n"
```
