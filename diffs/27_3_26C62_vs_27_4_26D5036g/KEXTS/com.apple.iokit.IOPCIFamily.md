## com.apple.iokit.IOPCIFamily

> `com.apple.iokit.IOPCIFamily`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`

```diff

-764.60.5.0.0
+764.80.2.0.0
   __TEXT.__const: 0xf18
   __TEXT.__cstring: 0x76ed
   __TEXT.__os_log: 0x5085
-  __TEXT_EXEC.__text: 0x42734
+  __TEXT_EXEC.__text: 0x427ac
   __TEXT_EXEC.__auth_stubs: 0x960
   __DATA.__data: 0xcc
   __DATA.__common: 0x430
Symbols:
+ __ZZN11IOPCIBridge17createEventSourceEP8OSObjectPFvS1_P16IOPCIEventSourcePK10IOPCIEventEjE21kalloc_type_view_6432
+ __ZZN15IOPCI2PCIBridge21startBridgeInterruptsEP9IOServiceE21kalloc_type_view_5797
+ __ZZN15IOPCI2PCIBridge4stopEP9IOServiceE21kalloc_type_view_6227
+ __ZZN16IOPCIEventSource4freeEvE21kalloc_type_view_6569
- __ZZN11IOPCIBridge17createEventSourceEP8OSObjectPFvS1_P16IOPCIEventSourcePK10IOPCIEventEjE21kalloc_type_view_6410
- __ZZN15IOPCI2PCIBridge21startBridgeInterruptsEP9IOServiceE21kalloc_type_view_5775
- __ZZN15IOPCI2PCIBridge4stopEP9IOServiceE21kalloc_type_view_6205
- __ZZN16IOPCIEventSource4freeEvE21kalloc_type_view_6547
Functions:
~ __ZN15IOPCI2PCIBridge15handleInterruptEP22IOInterruptEventSourcei : 6044 -> 6164
CStrings:
+ "23:17:27"
+ "Dec  4 2026"
- "16:38:57"
- "Nov 14 2026"
```
