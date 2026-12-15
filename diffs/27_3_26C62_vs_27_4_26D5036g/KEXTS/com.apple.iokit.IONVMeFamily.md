## com.apple.iokit.IONVMeFamily

> `com.apple.iokit.IONVMeFamily`

```diff

-877.40.5.0.0
-  __TEXT.__cstring: 0x10a34
+877.80.2.0.0
+  __TEXT.__cstring: 0x10afb
   __TEXT.__const: 0x740
-  __TEXT_EXEC.__text: 0x5c478
+  __TEXT_EXEC.__text: 0x5c628
   __TEXT_EXEC.__auth_stubs: 0xe10
   __DATA.__data: 0x46c
   __DATA.__common: 0x578

   __DATA_CONST.__kalloc_var: 0x690
   __DATA_CONST.__auth_got: 0x708
   __DATA_CONST.__got: 0x188
-  Functions: 3564
+  Functions: 3568
   Symbols:   2856
-  CStrings:  1767
+  CStrings:  1770
 
Symbols:
+ __ZN23AppleANS2NVMeController21ParseSanitizeCountersEPhj
+ __ZN27AppleEmbeddedNVMeController21ParseSanitizeCountersEPhj
- __ZN23AppleANS2NVMeController21ParseSanitizeCountersEPh
- __ZN27AppleEmbeddedNVMeController21ParseSanitizeCountersEPh
CStrings:
+ "%s::%d:nvme: CORE_DEBUG_EXPORT_STATS invalid size %u\n"
+ "%s::%d:nvme: CORE_DEBUG_EXPORT_STATS sizeOnly failed with status 0x%x\n"
+ "%s::%d:nvme: ParseSanitizeCounters: no sanitize counters found\n"
+ "virtual void AppleANS2NVMeController::ParseSanitizeCounters(uint8_t *, uint32_t)"
- "virtual void AppleANS2NVMeController::ParseSanitizeCounters(uint8_t *)"
```
