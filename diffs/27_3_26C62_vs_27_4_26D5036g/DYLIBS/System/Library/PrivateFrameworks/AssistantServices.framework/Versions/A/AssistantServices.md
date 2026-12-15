## AssistantServices

> `/System/Library/PrivateFrameworks/AssistantServices.framework/Versions/A/AssistantServices`

```diff

-3610.19.4.14.1
-  __TEXT.__text: 0x1a5d2c
-  __TEXT.__objc_methlist: 0x1f33c
+3615.1.3.0.0
+  __TEXT.__text: 0x1a61a4
+  __TEXT.__objc_methlist: 0x1f39c
   __TEXT.__const: 0x400
   __TEXT.__dlopen_cstrs: 0x421
   __TEXT.__gcc_except_tab: 0x2118
-  __TEXT.__cstring: 0x3c3a9
+  __TEXT.__cstring: 0x3c406
   __TEXT.__oslogstring: 0xfab6
   __TEXT.__ustring: 0x2ac
-  __TEXT.__unwind_info: 0x9ac8
+  __TEXT.__unwind_info: 0x9ae8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_catlist: 0x2a0
   __DATA_CONST.__objc_protolist: 0x5f8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xbf88
+  __DATA_CONST.__objc_selrefs: 0xbfd0
   __DATA_CONST.__objc_protorefs: 0x180
   __DATA_CONST.__objc_superrefs: 0xf10
   __DATA_CONST.__objc_arraydata: 0x2300
   __DATA_CONST.__got: 0x1798
   __AUTH_CONST.__const: 0x8500
   __AUTH_CONST.__cfstring: 0x28340
-  __AUTH_CONST.__objc_const: 0x367a0
+  __AUTH_CONST.__objc_const: 0x36810
   __AUTH_CONST.__objc_intobj: 0x2730
   __AUTH_CONST.__objc_dictobj: 0xd20
   __AUTH_CONST.__objc_arrayobj: 0x5a0

   __AUTH.__data: 0xd0
   __AUTH.__thread_vars: 0x30
   __AUTH.__thread_bss: 0x10
-  __DATA.__objc_ivar: 0x25d8
+  __DATA.__objc_ivar: 0x25e4
   __DATA.__data: 0x48c0
-  __DATA.__bss: 0xfa8
+  __DATA.__bss: 0xfb0
   __DATA.__common: 0x18
   __DATA_DIRTY.__objc_data: 0x1108
   __DATA_DIRTY.__data: 0x20

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 12145
-  Symbols:   26492
-  CStrings:  8488
+  Functions: 12155
+  Symbols:   26512
+  CStrings:  8489
 
Symbols:
+ +[AFFeatureFlags(SWEFeatureFlags) siriAIPromptFromSiriClassicEnabled]
+ +[AFLocalization _featureGateAppliesToThisDevice]
+ +[AFLocalization _setFeatureGateAppliesOverrideForTesting:]
+ +[AFVoiceInfo(AFLocalizationAdditions) _allVoicesForSiriSessionLanguage:includeGatedVoices:]
+ -[AFLocalization _loadInfoForVoicesWithLanguageCode:includeGatedVoices:]
+ -[AFLocalization _voiceMapsIncludingGatedVoices:]
+ -[AFLocalization _voiceNamesForOutputLanguageCode:gender:includeGatedVoices:]
+ -[AFLocalization _voicesFromVoiceMapWithLanguage:includeGatedVoices:]
+ GCC_except_table10015
+ GCC_except_table10237
+ GCC_except_table10238
+ GCC_except_table10242
+ GCC_except_table10432
+ GCC_except_table10603
+ GCC_except_table10631
+ GCC_except_table10728
+ GCC_except_table10732
+ GCC_except_table10736
+ GCC_except_table10765
+ GCC_except_table11116
+ GCC_except_table11118
+ GCC_except_table11121
+ GCC_except_table11134
+ GCC_except_table11205
+ GCC_except_table11220
+ GCC_except_table11245
+ GCC_except_table11251
+ GCC_except_table11410
+ GCC_except_table11414
+ GCC_except_table11416
+ GCC_except_table11419
+ GCC_except_table11425
+ GCC_except_table11432
+ GCC_except_table11639
+ GCC_except_table11963
+ GCC_except_table12104
+ GCC_except_table12107
+ GCC_except_table12109
+ GCC_except_table8182
+ GCC_except_table8256
+ GCC_except_table8267
+ GCC_except_table8300
+ GCC_except_table8303
+ GCC_except_table8381
+ GCC_except_table8388
+ GCC_except_table8400
+ GCC_except_table8411
+ GCC_except_table8428
+ GCC_except_table8514
+ GCC_except_table8516
+ GCC_except_table8540
+ GCC_except_table8663
+ GCC_except_table8726
+ GCC_except_table8729
+ GCC_except_table8733
+ GCC_except_table8752
+ GCC_except_table8766
+ GCC_except_table8843
+ GCC_except_table8901
+ GCC_except_table8927
+ GCC_except_table8954
+ GCC_except_table9205
+ GCC_except_table9334
+ GCC_except_table9385
+ GCC_except_table9485
+ GCC_except_table9589
+ GCC_except_table9691
+ GCC_except_table9882
+ GCC_except_table9887
+ _OBJC_IVAR_$_AFLocalization._cachedUngatedVoiceMaps
+ _OBJC_IVAR_$_AFLocalization._cachedUngatedVoiceMapsSource
+ _OBJC_IVAR_$_AFLocalization._cachedVoiceMapsSignature
+ _OBJC_IVAR_$_AFLocalization._cachedVoiceMapsUnfilteredSource
+ ___copy_constructor_8_8_s0_s8_s16_s24
+ ___move_assignment_8_8_s0_s8_s16_s24
+ _objc_msgSend$_allVoicesForSiriSessionLanguage:includeGatedVoices:
+ _objc_msgSend$_featureGateAppliesToThisDevice
+ _objc_msgSend$_loadInfoForVoicesWithLanguageCode:includeGatedVoices:
+ _objc_msgSend$_voiceMapsIncludingGatedVoices:
+ _objc_msgSend$_voiceNamesForOutputLanguageCode:gender:includeGatedVoices:
+ _objc_msgSend$_voicesFromVoiceMapWithLanguage:includeGatedVoices:
+ _objc_msgSend$selectableAssistantVoiceMaps
+ _sFeatureGateOverrideForTesting
- GCC_except_table10005
- GCC_except_table10222
- GCC_except_table10227
- GCC_except_table10228
- GCC_except_table10422
- GCC_except_table10593
- GCC_except_table10621
- GCC_except_table10718
- GCC_except_table10722
- GCC_except_table10726
- GCC_except_table10755
- GCC_except_table11106
- GCC_except_table11108
- GCC_except_table11111
- GCC_except_table11124
- GCC_except_table11195
- GCC_except_table11210
- GCC_except_table11235
- GCC_except_table11241
- GCC_except_table11400
- GCC_except_table11404
- GCC_except_table11406
- GCC_except_table11409
- GCC_except_table11415
- GCC_except_table11422
- GCC_except_table11629
- GCC_except_table11953
- GCC_except_table12094
- GCC_except_table12097
- GCC_except_table12099
- GCC_except_table8181
- GCC_except_table8255
- GCC_except_table8266
- GCC_except_table8299
- GCC_except_table8302
- GCC_except_table8379
- GCC_except_table8383
- GCC_except_table8393
- GCC_except_table8404
- GCC_except_table8419
- GCC_except_table8504
- GCC_except_table8506
- GCC_except_table8530
- GCC_except_table8653
- GCC_except_table8716
- GCC_except_table8719
- GCC_except_table8723
- GCC_except_table8742
- GCC_except_table8756
- GCC_except_table8833
- GCC_except_table8891
- GCC_except_table8917
- GCC_except_table8944
- GCC_except_table9195
- GCC_except_table9324
- GCC_except_table9375
- GCC_except_table9475
- GCC_except_table9579
- GCC_except_table9681
- GCC_except_table9872
- GCC_except_table9877
- _OBJC_IVAR_$_AFLocalization._cachedVoiceMapsSource
- _objc_msgSend$_voiceMaps
CStrings:
+ "+[AFVoiceInfo(AFLocalizationAdditions) _allVoicesForSiriSessionLanguage:includeGatedVoices:]"
+ "-[AFLocalization _loadInfoForVoicesWithLanguageCode:includeGatedVoices:]"
+ "-[AFLocalization _voicesFromVoiceMapWithLanguage:includeGatedVoices:]"
+ "siri_ai_prompt_from_siri_classic"
- "+[AFVoiceInfo(AFLocalizationAdditions) allVoicesForSiriSessionLanguage:]"
- "-[AFLocalization _voicesFromVoiceMapWithLanguage:]"
- "-[AFLocalization loadInfoForVoicesWithLanguageCode:]"
```
