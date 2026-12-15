## com.apple.driver.ApplePassthroughPPM

> `com.apple.driver.ApplePassthroughPPM`

```diff

-1191.60.11.0.0
+1191.80.6.0.0
   __TEXT.__const: 0x1170
-  __TEXT.__cstring: 0xffb2
-  __TEXT.__os_log: 0x4698
-  __TEXT_EXEC.__text: 0x58708
+  __TEXT.__cstring: 0xffc4
+  __TEXT.__os_log: 0x473a
+  __TEXT_EXEC.__text: 0x58778
   __TEXT_EXEC.__auth_stubs: 0x7c0
-  __DATA.__data: 0x160
+  __DATA.__data: 0x168
   __DATA.__common: 0x578
   __DATA.__bss: 0x1f8
   __DATA_CONST.__mod_init_func: 0xf8

   __DATA_CONST.__got: 0xe0
   __DATA_CONST.__auth_ptr: 0x10
   Functions: 2373
-  Symbols:   2589
-  CStrings:  1932
+  Symbols:   2591
+  CStrings:  1935
 
Symbols:
+ __ZZN16ApplePPMIntfAPIs16getImpedanceDataEPP7OSArrayS2_PP12OSDictionaryE11_os_log_fmt_4
+ __ZZN23ApplePPMBatteryModel4RCnwEmE20kalloc_type_view_391
+ __ZZN35ApplePPMCPMSSystemCapabilityMonitor25readBatteryMissingFromASBEvE11_os_log_fmt_2
- __ZZN23ApplePPMBatteryModel4RCnwEmE20kalloc_type_view_390
Functions:
~ __ZN12ApplePPMCPMS30configureBatteryAbsentHandlingEv : 308 -> 232
~ __ZN18ApplePPMUserClient27batteryIntfGetImpedanceDataEP22ppmbatteryIntfAPIInReqP24ppmbatteryIntfAPIOutReq0 : 1500 -> 1516
~ __ZN35ApplePPMCPMSSystemCapabilityMonitor25readBatteryMissingFromASBEv : 456 -> 540
~ __ZN16ApplePPMIntfAPIs16getImpedanceDataEPP7OSArrayS2_PP12OSDictionary : 1196 -> 1272
~ __ZN16ApplePPMIntfAPIs10reqIntfAPIEP12OSDictionaryPS1_ : 320 -> 324
~ __ZN23ApplePPMBatteryModel4RC20calculateRCImpedanceEfP24batteryModelInterfaceAPIh : 1420 -> 1428
CStrings:
+ "%s::%s:Error: calculateRCImpedance failed for DOD %d temp %d\n\n"
+ "%s::%s:PPM: readBatteryMissingFromASB: failed to find AppleSmartBatteryPack for battery index %d\n\n"
+ "kPPMOutImpdDataR4"
+ "kPPMOutImpdDataRFreq4"
- "kPPMOutImpdDataRFreq0"
```
