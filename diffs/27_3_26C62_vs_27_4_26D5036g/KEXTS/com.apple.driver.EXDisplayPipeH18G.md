## com.apple.driver.EXDisplayPipeH18G

> `com.apple.driver.EXDisplayPipeH18G`

```diff

-9.2.20.0.0
+9.4.3.0.0
   __TEXT.__const: 0x50
-  __TEXT.__cstring: 0x2cf7
-  __TEXT_EXEC.__text: 0xa280
-  __TEXT_EXEC.__auth_stubs: 0x4c0
+  __TEXT.__cstring: 0x2d75
+  __TEXT_EXEC.__text: 0xa370
+  __TEXT_EXEC.__auth_stubs: 0x4e0
   __DATA.__data: 0xc4
   __DATA.__common: 0x60
   __DATA.__bss: 0x10

   __DATA_CONST.__mod_term_func: 0x10
   __DATA_CONST.__const: 0x1830
   __DATA_CONST.__kalloc_type: 0x80
-  __DATA_CONST.__auth_got: 0x260
+  __DATA_CONST.__auth_got: 0x270
   __DATA_CONST.__got: 0x38
   Functions: 193
-  Symbols:   600
+  Symbols:   602
   CStrings:  265
 
Symbols:
+ _tb_message_raw_decode_u16
+ _tb_message_raw_decode_u32
Functions:
~ __ZN13EXDisplayPipe14wait_for_powerEb : 332 -> 336
~ __ZN13EXDisplayPipe24wait_for_action_completeEPK19EXDisplayPipeStatusy : 516 -> 520
~ __ZZN13EXDisplayPipe13setIndicatorsEPK19EXDisplayPipeStatusEN3$_08__invokeEP8OSObjectPvS6_S6_S6_ : 500 -> 540
~ __ZZN13EXDisplayPipe9getStatusEP19EXDisplayPipeStatusEN3$_08__invokeEP8OSObjectPvS5_S5_S5_ : 832 -> 836
~ _exdisplaypipetightbeamcommon_exdisplaypipecompanionstatus__decode : 412 -> 508
~ _exdisplaypipecompanioninterface_exdisplaypipecompaniondebuginterface_setindicators : 856 -> 944
~ _exdisplaypipecompanioninterface_exdisplaypipecompaniondebuginterface_getstatusforcompanion : 472 -> 476
CStrings:
+ "v424@?0{exdisplaypipetightbeamcommon_exdisplaypipecompanionstatus__opt_s=B{exdisplaypipetightbeamcommon_exdisplaypipecompanionstatus_s=QQBBB[4{exdisplaypipetightbeamcommon_exdisplaypipeindicatorstatus_s={exdisplaypipetightbeamcommon_exdisplaypipeindicator__opt_s=BI}SSSSfBB}]{exdisplaypipetightbeamcommon_exdisplaypipehealthreport_s=B{exdisplaypipetightbeamcommon_exdisplaypipehealthrecord_s=BQ}{exdisplaypipetightbeamcommon_exdisplaypipehealthrecord_s=BQ}{exdisplaypipetightbeamcommon_exdisplaypipehealthrecord_s=BQ}{exdisplaypipetightbeamcommon_exdisplaypipehealthrecord_s=BQ}{exdisplaypipetightbeamcommon_exdisplaypipehealthrecord_s=BQ}}[10Q][10Q]CC{exdisplaypipetightbeamcommon_exdisplaypiperefverificationconfig_s=BQ{exdisplaypipetightbeamcommon_exdisplaypiperect_s=SSSS}I}}}8"
- "v392@?0{exdisplaypipetightbeamcommon_exdisplaypipecompanionstatus__opt_s=B{exdisplaypipetightbeamcommon_exdisplaypipecompanionstatus_s=QQBBB[4{exdisplaypipetightbeamcommon_exdisplaypipeindicatorstatus_s={exdisplaypipetightbeamcommon_exdisplaypipeindicator__opt_s=BI}SSSSfBB}]{exdisplaypipetightbeamcommon_exdisplaypipehealthreport_s=B{exdisplaypipetightbeamcommon_exdisplaypipehealthrecord_s=BQ}{exdisplaypipetightbeamcommon_exdisplaypipehealthrecord_s=BQ}{exdisplaypipetightbeamcommon_exdisplaypipehealthrecord_s=BQ}{exdisplaypipetightbeamcommon_exdisplaypipehealthrecord_s=BQ}{exdisplaypipetightbeamcommon_exdisplaypipehealthrecord_s=BQ}}[10Q][10Q]CC}}8"
```
