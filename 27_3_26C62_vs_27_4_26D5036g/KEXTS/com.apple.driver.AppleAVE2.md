## com.apple.driver.AppleAVE2

> `com.apple.driver.AppleAVE2`

```diff

-913.71.1.0.0
+913.75.1.0.0
   __TEXT.__const: 0x4b6c0
-  __TEXT.__cstring: 0x49173
-  __TEXT.__os_log: 0x5df09
-  __TEXT_EXEC.__text: 0x1d28c8
+  __TEXT.__cstring: 0x4968d
+  __TEXT.__os_log: 0x5e392
+  __TEXT_EXEC.__text: 0x1d3f08
   __TEXT_EXEC.__auth_stubs: 0x7b0
   __DATA.__data: 0x2c8
   __DATA.__common: 0x130

   __DATA_CONST.__auth_got: 0x3d8
   __DATA_CONST.__got: 0xe0
   __DATA_CONST.__auth_ptr: 0x8
-  Functions: 2998
-  Symbols:   11841
-  CStrings:  9936
+  Functions: 3008
+  Symbols:   11871
+  CStrings:  9967
 
Symbols:
+ __Z15AVE_CheckWtPredPK17_S_VC_WtPred_Info
+ __Z24AVE_UCInfoMin_Check_Stop12_E_AVE_DevID17_E_AVE_ClientTypeP16_S_AVE_FrameInfo
+ __Z25AVE_UCInfoMin_Check_Flush12_E_AVE_DevID17_E_AVE_ClientTypeP16_S_AVE_FrameInfo
+ __Z25AVE_UCInfoMin_Check_Reset12_E_AVE_DevID17_E_AVE_ClientTypeP16_S_AVE_FrameInfo
+ __Z25AVE_UCInfoMin_Check_Start12_E_AVE_DevID17_E_AVE_ClientTypeP16_S_AVE_FrameInfoP35AVE_SessionSettings_UserKernel_Data
+ __Z27AVE_UCInfoMin_Check_Prepare12_E_AVE_DevID17_E_AVE_ClientTypeP35AVE_SessionSettings_UserKernel_Data
+ __Z27AVE_UCInfoMin_Check_Process12_E_AVE_DevID17_E_AVE_ClientTypeP16_S_AVE_FrameInfo
+ __Z28AVE_UCInfoMin_Check_Complete12_E_AVE_DevID17_E_AVE_ClientTypeP16_S_AVE_FrameInfo
+ __Z30AVE_UCInfoMin_Sanitize_SessionP18_S_AVE_Session_CfgP15_U_AVE_Prop_CfgP16AVE_VIDEO_PARAMSP23AVE_VIDEO_PARAMS_DRIVER
+ __ZL19AVE_WtPred_CheckRefPK17_S_VC_WtPred_Infobi
+ __ZZ15AVE_CheckWtPredPK17_S_VC_WtPred_InfoE11_os_log_fmt
+ __ZZ15AVE_CheckWtPredPK17_S_VC_WtPred_InfoE11_os_log_fmt_0
+ __ZZ15AVE_CheckWtPredPK17_S_VC_WtPred_InfoE11_os_log_fmt_1
+ __ZZ15AVE_Client_StopP13_S_AVE_ClientP14_S_AVE_TimeOutiE11_os_log_fmt_5
+ __ZZ16AVE_Client_FlushP13_S_AVE_ClientP14_S_AVE_TimeOutiE11_os_log_fmt_6
+ __ZZ16AVE_Client_ResetP13_S_AVE_ClientP14_S_AVE_TimeOutiE11_os_log_fmt_6
+ __ZZ16AVE_Client_StartP13_S_AVE_ClientP14_S_AVE_TimeOutjiP21_S_AVE_SurfaceIDInSetP35AVE_SessionSettings_UserKernel_DataPKcE11_os_log_fmt__29_
+ __ZZ17AVE_Client_VerifyP13_S_AVE_ClientbP35AVE_SessionSettings_UserKernel_DataE11_os_log_fmt_0
+ __ZZ18AVE_Client_PrepareP13_S_AVE_ClientP14_S_AVE_TimeOutP21_S_AVE_SurfaceIDInSetP35AVE_SessionSettings_UserKernel_DataPKcE11_os_log_fmt__12_
+ __ZZ18AVE_Client_ProcessP13_S_AVE_ClientP14_S_AVE_TimeOutiE11_os_log_fmt_7
+ __ZZ19AVE_Client_CompleteP13_S_AVE_ClientP14_S_AVE_TimeOutiE11_os_log_fmt_6
+ __ZZ24AVE_UCInfoMin_Check_Stop12_E_AVE_DevID17_E_AVE_ClientTypeP16_S_AVE_FrameInfoE11_os_log_fmt
+ __ZZ25AVE_UCInfoMin_Check_Flush12_E_AVE_DevID17_E_AVE_ClientTypeP16_S_AVE_FrameInfoE11_os_log_fmt
+ __ZZ25AVE_UCInfoMin_Check_Reset12_E_AVE_DevID17_E_AVE_ClientTypeP16_S_AVE_FrameInfoE11_os_log_fmt
+ __ZZ25AVE_UCInfoMin_Check_Start12_E_AVE_DevID17_E_AVE_ClientTypeP16_S_AVE_FrameInfoP35AVE_SessionSettings_UserKernel_DataE11_os_log_fmt
+ __ZZ27AVE_UCInfoMin_Check_Prepare12_E_AVE_DevID17_E_AVE_ClientTypeP35AVE_SessionSettings_UserKernel_DataE11_os_log_fmt
+ __ZZ27AVE_UCInfoMin_Check_Process12_E_AVE_DevID17_E_AVE_ClientTypeP16_S_AVE_FrameInfoE11_os_log_fmt
+ __ZZ28AVE_Client_Enc_Check_ProcessP13_S_AVE_ClientP16_S_AVE_FrameInfoE11_os_log_fmt_8
+ __ZZ28AVE_UCInfoMin_Check_Complete12_E_AVE_DevID17_E_AVE_ClientTypeP16_S_AVE_FrameInfoE11_os_log_fmt
+ __ZZ30AVE_UCInfoMin_Sanitize_SessionP18_S_AVE_Session_CfgP15_U_AVE_Prop_CfgP16AVE_VIDEO_PARAMSP23AVE_VIDEO_PARAMS_DRIVERE11_os_log_fmt
CStrings:
+ "%lld %d AVE %s: %s:%d %s | failed to sanitize session %p %d %d"
+ "%lld %d AVE %s: %s:%d %s | failed to sanitize session %p %d %d\n"
+ "%lld %d AVE %s: %s:%d %s | invalid UCInfo min %p %lld %p %d %d"
+ "%lld %d AVE %s: %s:%d %s | invalid UCInfo min %p %lld %p %d %d\n"
+ "%lld %d AVE %s: %s:%d %s | invalid UCInfo min %p %lld %p %p %p %d"
+ "%lld %d AVE %s: %s:%d %s | invalid UCInfo min %p %lld %p %p %p %d\n"
+ "%lld %d AVE %s: %s:%d %s | invalid WP parameters %p ref %d"
+ "%lld %d AVE %s: %s:%d %s | invalid WP parameters %p ref %d\n"
+ "%lld %d AVE %s: %s:%d %s | invalid WP weight denominator %p %d %d %d"
+ "%lld %d AVE %s: %s:%d %s | invalid WP weight denominator %p %d %d %d\n"
+ "%lld %d AVE %s: %s:%d %s | wrong WP info %p %lld %p %u %d"
+ "%lld %d AVE %s: %s:%d %s | wrong WP info %p %lld %p %u %d\n"
+ "%lld %d AVE %s: %s:%d %s | wrong parameter %d %d %p %p"
+ "%lld %d AVE %s: %s:%d %s | wrong parameter %d %d %p %p\n"
+ "%lld %d AVE %s: %s:%d %s | wrong parameter %p %p %p %p"
+ "%lld %d AVE %s: %s:%d %s | wrong parameter %p %p %p %p\n"
+ "23:16:45"
+ "913.75.1"
+ "AVE_CheckWtPred"
+ "AVE_UCInfoMin_Check_Complete"
+ "AVE_UCInfoMin_Check_Flush"
+ "AVE_UCInfoMin_Check_Prepare"
+ "AVE_UCInfoMin_Check_Process"
+ "AVE_UCInfoMin_Check_Reset"
+ "AVE_UCInfoMin_Check_Start"
+ "AVE_UCInfoMin_Check_Stop"
+ "AVE_UCInfoMin_Sanitize_Session"
+ "AVE_WtPred_CheckRef(psWP, false, i) && AVE_WtPred_CheckRef(psWP, true, i)"
+ "AVE_WtPred_InRange(psWP->luma_log2_weight_denom, 0, iDenomMax) && AVE_WtPred_InRange(psWP->chroma_log2_weight_denom, 0, iDenomMax) && AVE_WtPred_InRange(psWP->delta_chroma_log2_weight_denom, -iDenomMax, iDenomMax) && AVE_WtPred_InRange(psWP->luma_log2_weight_denom + psWP->delta_chroma_log2_weight_denom, 0, iDenomMax)"
+ "Dec  4 2026"
+ "pIn != nullptr && pInitInfo != nullptr"
+ "pInitInfo != nullptr"
+ "pSessionCfg != nullptr && pPropCfg != nullptr && pVideoParams != nullptr && pVideoParamsDriver != nullptr"
+ "psWP != nullptr"
- "18:26:50"
- "913.71.1"
- "Nov 14 2026"
```
