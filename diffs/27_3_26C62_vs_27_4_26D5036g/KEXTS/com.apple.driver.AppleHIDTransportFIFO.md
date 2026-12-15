## com.apple.driver.AppleHIDTransportFIFO

> `com.apple.driver.AppleHIDTransportFIFO`

```diff

-10420.1.0.0.0
+10430.3.0.0.0
   __TEXT.__const: 0x8
-  __TEXT.__cstring: 0x2c53
-  __TEXT_EXEC.__text: 0x1265c
+  __TEXT.__cstring: 0x2c82
+  __TEXT_EXEC.__text: 0x12748
   __TEXT_EXEC.__auth_stubs: 0x3e0
   __DATA.__data: 0xc8
   __DATA.__common: 0x60

   __DATA_CONST.__kalloc_type: 0x2c0
   __DATA_CONST.__auth_got: 0x1f0
   __DATA_CONST.__got: 0xb8
-  Functions: 355
+  Functions: 356
   Symbols:   709
-  CStrings:  290
+  CStrings:  291
 
Symbols:
+ __ZZN32AppleHIDTransportProtocolSCMFIFO11togglePowerEPNS_22TogglePowerThreadParamEE21kalloc_type_view_1628
+ __ZZN32AppleHIDTransportProtocolSCMFIFO18memoryDumpCompleteEPNS_29MemoryDumpCompleteThreadParamEE21kalloc_type_view_1735
+ __ZZN32AppleHIDTransportProtocolSCMFIFO22handleMemoryDumpReportEP24IOBufferMemoryDescriptorE21kalloc_type_view_1703
+ __ZZN32AppleHIDTransportProtocolSCMFIFO30handleTogglePowerRequestReportEP24IOBufferMemoryDescriptorE21kalloc_type_view_1606
- __ZZN32AppleHIDTransportProtocolSCMFIFO11togglePowerEPNS_22TogglePowerThreadParamEE21kalloc_type_view_1626
- __ZZN32AppleHIDTransportProtocolSCMFIFO18memoryDumpCompleteEPNS_29MemoryDumpCompleteThreadParamEE21kalloc_type_view_1733
- __ZZN32AppleHIDTransportProtocolSCMFIFO22handleMemoryDumpReportEP24IOBufferMemoryDescriptorE21kalloc_type_view_1701
- __ZZN32AppleHIDTransportProtocolSCMFIFO30handleTogglePowerRequestReportEP24IOBufferMemoryDescriptorE21kalloc_type_view_1604
Functions:
~ __ZN32AppleHIDTransportProtocolSCMFIFO14setReportGatedEPhS0_P18IOMemoryDescriptorP15IOHIDReportType : 3736 -> 3816
+ __ZN32AppleHIDTransportProtocolSCMFIFO14setReportGatedEPhS0_P18IOMemoryDescriptorP15IOHIDReportType.cold.20
CStrings:
+ "report->getLength() <= _controlPayloadCapacity"
```
