## com.apple.driver.AppleHIDTransport

> `com.apple.driver.AppleHIDTransport`

```diff

-10420.1.0.0.0
-  __TEXT.__cstring: 0xcce8
+10430.3.0.0.0
+  __TEXT.__cstring: 0xcedb
   __TEXT.__const: 0x3c8
   __TEXT.__os_log: 0x28d
-  __TEXT_EXEC.__text: 0x74714
+  __TEXT_EXEC.__text: 0x75220
   __TEXT_EXEC.__auth_stubs: 0x930
   __DATA.__data: 0xc8
   __DATA.__common: 0x498
   __DATA.__bss: 0x130
   __DATA_CONST.__mod_init_func: 0xd0
   __DATA_CONST.__mod_term_func: 0xd0
-  __DATA_CONST.__const: 0xec10
-  __DATA_CONST.__kalloc_type: 0xa80
+  __DATA_CONST.__const: 0xec30
+  __DATA_CONST.__kalloc_type: 0xb40
   __DATA_CONST.__auth_got: 0x498
   __DATA_CONST.__got: 0x160
-  Functions: 2316
-  Symbols:   2241
-  CStrings:  1510
+  Functions: 2327
+  Symbols:   2247
+  CStrings:  1518
 
Symbols:
+ __ZN27AppleHIDTransportManagement28handlePowerStateCycleRequestEP18IOMemoryDescriptor
+ __ZN27AppleHIDTransportManagement38handlePowerStateCycleRequestFromThreadEPNS_33PowerStateCycleRequestThreadParamE
+ __ZZN27AppleHIDTransportManagement18handleResetRequestEP18IOMemoryDescriptorE20kalloc_type_view_779
+ __ZZN27AppleHIDTransportManagement18handleResetRequestEP18IOMemoryDescriptorE20kalloc_type_view_810
+ __ZZN27AppleHIDTransportManagement19handleConfigRequestEP18IOMemoryDescriptorE20kalloc_type_view_726
+ __ZZN27AppleHIDTransportManagement23handleMemoryDumpRequestEP18IOMemoryDescriptorE20kalloc_type_view_850
+ __ZZN27AppleHIDTransportManagement28handlePowerStateCycleRequestEP18IOMemoryDescriptorE21kalloc_type_view_1889
+ __ZZN27AppleHIDTransportManagement28handlePowerStateCycleRequestEP18IOMemoryDescriptorE21kalloc_type_view_1893
+ __ZZN27AppleHIDTransportManagement29handleConfigRequestFromThreadEPNS_24ConfigRequestThreadParamEE21kalloc_type_view_1710
+ __ZZN27AppleHIDTransportManagement33handleMemoryDumpRequestFromThreadEPNS_34HandleMemoryDumpRequestThreadParamEE20kalloc_type_view_880
+ __ZZN27AppleHIDTransportManagement38handlePowerStateCycleRequestFromThreadEPNS_33PowerStateCycleRequestThreadParamEE21kalloc_type_view_1931
+ __ZZZN27AppleHIDTransportManagement18handleResetRequestEP18IOMemoryDescriptorENK3$_0clEPvS3_E20kalloc_type_view_805
+ ____ZN27AppleHIDTransportManagement38handlePowerStateCycleRequestFromThreadEPNS_33PowerStateCycleRequestThreadParamE_block_invoke
- __ZZN27AppleHIDTransportManagement18handleResetRequestEP18IOMemoryDescriptorE20kalloc_type_view_781
- __ZZN27AppleHIDTransportManagement18handleResetRequestEP18IOMemoryDescriptorE20kalloc_type_view_812
- __ZZN27AppleHIDTransportManagement19handleConfigRequestEP18IOMemoryDescriptorE20kalloc_type_view_728
- __ZZN27AppleHIDTransportManagement23handleMemoryDumpRequestEP18IOMemoryDescriptorE20kalloc_type_view_852
- __ZZN27AppleHIDTransportManagement29handleConfigRequestFromThreadEPNS_24ConfigRequestThreadParamEE21kalloc_type_view_1712
- __ZZN27AppleHIDTransportManagement33handleMemoryDumpRequestFromThreadEPNS_34HandleMemoryDumpRequestThreadParamEE20kalloc_type_view_882
- __ZZZN27AppleHIDTransportManagement18handleResetRequestEP18IOMemoryDescriptorENK3$_0clEPvS3_E20kalloc_type_view_807
CStrings:
+ "1122"
+ "[0x%llx][%llx][%s::%s]: ERROR!! Power state cycle request for %s failed at number %u power state %u, stop the rest of the power state transitions"
+ "[0x%llx][%llx][%s::%s]: Handling power state cycle request for interfaceId %u, %u power states in the cycle"
+ "handlePowerStateCycleRequest"
+ "handlePowerStateCycleRequestFromThread_block_invoke"
+ "report->getLength() >= sizeof(request) + request.numPowerStates"
+ "request.numPowerStates <= kMaxPowerStateCycleRequestNum"
+ "site.PowerStateCycleRequestThreadParam"
```
