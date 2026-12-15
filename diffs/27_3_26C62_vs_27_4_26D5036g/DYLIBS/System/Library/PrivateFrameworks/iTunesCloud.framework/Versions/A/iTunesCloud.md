## iTunesCloud

> `/System/Library/PrivateFrameworks/iTunesCloud.framework/Versions/A/iTunesCloud`

```diff

-4026.300.16.0.0
-  __TEXT.__text: 0x31f9b8
-  __TEXT.__objc_methlist: 0x1891c
+4026.400.9.0.0
+  __TEXT.__text: 0x320924
+  __TEXT.__objc_methlist: 0x1897c
   __TEXT.__const: 0x272e8
   __TEXT.__dlopen_cstrs: 0x2ff
   __TEXT.__gcc_except_tab: 0x2a58
-  __TEXT.__cstring: 0x177f6
-  __TEXT.__oslogstring: 0x21ffb
+  __TEXT.__cstring: 0x17840
+  __TEXT.__oslogstring: 0x220e1
   __TEXT.__ustring: 0x8e
-  __TEXT.__unwind_info: 0x8270
+  __TEXT.__unwind_info: 0x82b8
   __TEXT.__eh_frame: 0x48
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x2c10
+  __DATA_CONST.__const: 0x2c30
   __DATA_CONST.__objc_classlist: 0xdd8
   __DATA_CONST.__objc_catlist: 0x78
   __DATA_CONST.__objc_protolist: 0x2f0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xa570
+  __DATA_CONST.__objc_selrefs: 0xa5c0
   __DATA_CONST.__objc_protorefs: 0xc8
   __DATA_CONST.__objc_superrefs: 0xc00
   __DATA_CONST.__objc_arraydata: 0x498
-  __DATA_CONST.__got: 0x1060
-  __AUTH_CONST.__const: 0x17b00
-  __AUTH_CONST.__cfstring: 0x18a40
-  __AUTH_CONST.__objc_const: 0x319e8
+  __DATA_CONST.__got: 0x1078
+  __AUTH_CONST.__const: 0x17c40
+  __AUTH_CONST.__cfstring: 0x18a00
+  __AUTH_CONST.__objc_const: 0x319b8
   __AUTH_CONST.__objc_intobj: 0x468
   __AUTH_CONST.__objc_arrayobj: 0x48
   __AUTH_CONST.__objc_dictobj: 0x258
   __AUTH_CONST.__auth_got: 0x998
   __AUTH.__objc_data: 0x280
-  __DATA.__objc_ivar: 0x24d8
+  __DATA.__objc_ivar: 0x24cc
   __DATA.__data: 0x2aa8
   __DATA.__bss: 0x428
   __DATA.__common: 0xa58

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
-  Functions: 10179
-  Symbols:   21299
-  CStrings:  5448
+  Functions: 10195
+  Symbols:   21332
+  CStrings:  5453
 
Symbols:
+ +[ICMusicSubscriptionStatusRequestOperation loadAgeCategoryForRequestContext:completion:]
+ -[ACAccount(ICAccountAdditions) ic_ageCategory]
+ -[ACAccount(ICAccountAdditions) ic_loadAgeCategoryWithTimeout:completion:]
+ -[ICDefaults cachedAgeCategoryByDSID]
+ -[ICDefaults setCachedAgeCategory:forDSID:]
+ -[ICDefaults setCachedAgeCategoryByDSID:]
+ -[ICMusicSubscriptionStatus ageCategory]
+ -[ICMusicSubscriptionStatus initWithResponseDictionary:ageCategory:]
+ -[ICMusicSubscriptionStatusRequestOperation _performSubscriptionStatusURLRequestAndAgeCategoryLoadWithRequestContext:subscriptionStatusURL:completion:]
+ -[ICMusicSubscriptionStatusRequestOperation _performSubscriptionStatusURLRequestWithRequestContext:subscriptionStatusURL:ageCategory:allowsAuthentication:completion:]
+ -[ICMusicSubscriptionStatusResponse initWithPropertyListRepresentation:ageCategory:]
+ -[ICMusicSubscriptionStatusResponse initWithResponseDictionary:expirationDate:ageCategory:]
+ -[ICMutableMusicSubscriptionStatus setAgeCategory:]
+ -[ICMutableUserIdentityProperties setAgeCategory:]
+ -[ICUserIdentityProperties ageCategory]
+ GCC_except_table2292
+ GCC_except_table2308
+ GCC_except_table2359
+ GCC_except_table2365
+ GCC_except_table2372
+ GCC_except_table2400
+ GCC_except_table2415
+ GCC_except_table2422
+ GCC_except_table2427
+ GCC_except_table2430
+ GCC_except_table2443
+ GCC_except_table2539
+ GCC_except_table2579
+ GCC_except_table2616
+ GCC_except_table2971
+ GCC_except_table3023
+ GCC_except_table3192
+ GCC_except_table3209
+ GCC_except_table3222
+ GCC_except_table3246
+ GCC_except_table3256
+ GCC_except_table3355
+ GCC_except_table3634
+ GCC_except_table3640
+ GCC_except_table3643
+ GCC_except_table3658
+ GCC_except_table3669
+ GCC_except_table3688
+ GCC_except_table3728
+ GCC_except_table3744
+ GCC_except_table3857
+ GCC_except_table4018
+ GCC_except_table4185
+ GCC_except_table4228
+ GCC_except_table4338
+ GCC_except_table4342
+ GCC_except_table4344
+ GCC_except_table4348
+ GCC_except_table4355
+ GCC_except_table4359
+ GCC_except_table4374
+ GCC_except_table4378
+ GCC_except_table4557
+ GCC_except_table4610
+ GCC_except_table4617
+ GCC_except_table4622
+ GCC_except_table4686
+ GCC_except_table4728
+ GCC_except_table4732
+ GCC_except_table4734
+ GCC_except_table4801
+ GCC_except_table4878
+ GCC_except_table5040
+ GCC_except_table5109
+ GCC_except_table5190
+ GCC_except_table5350
+ GCC_except_table5607
+ GCC_except_table5711
+ GCC_except_table5758
+ GCC_except_table5782
+ GCC_except_table5823
+ GCC_except_table5824
+ GCC_except_table5899
+ GCC_except_table5917
+ GCC_except_table6177
+ GCC_except_table6185
+ GCC_except_table6193
+ GCC_except_table6204
+ GCC_except_table6205
+ GCC_except_table6206
+ GCC_except_table6208
+ GCC_except_table6213
+ GCC_except_table6218
+ GCC_except_table6223
+ GCC_except_table6234
+ GCC_except_table6250
+ GCC_except_table6258
+ GCC_except_table6267
+ GCC_except_table6277
+ GCC_except_table6311
+ GCC_except_table6354
+ GCC_except_table6361
+ GCC_except_table6362
+ GCC_except_table6422
+ GCC_except_table6425
+ GCC_except_table6445
+ GCC_except_table6468
+ GCC_except_table6506
+ GCC_except_table6509
+ GCC_except_table6610
+ GCC_except_table6833
+ GCC_except_table7007
+ GCC_except_table7011
+ GCC_except_table7013
+ GCC_except_table7040
+ GCC_except_table7086
+ GCC_except_table7260
+ GCC_except_table7392
+ GCC_except_table7512
+ GCC_except_table7526
+ GCC_except_table7553
+ GCC_except_table7630
+ GCC_except_table7645
+ GCC_except_table7668
+ GCC_except_table7679
+ GCC_except_table7722
+ GCC_except_table7723
+ GCC_except_table7724
+ GCC_except_table7725
+ GCC_except_table7726
+ GCC_except_table7767
+ GCC_except_table7785
+ GCC_except_table7837
+ GCC_except_table7840
+ GCC_except_table7851
+ GCC_except_table7860
+ GCC_except_table7908
+ GCC_except_table8010
+ GCC_except_table8043
+ GCC_except_table8109
+ GCC_except_table8537
+ GCC_except_table8541
+ GCC_except_table8545
+ GCC_except_table8567
+ GCC_except_table8574
+ GCC_except_table8587
+ GCC_except_table8592
+ GCC_except_table8627
+ GCC_except_table8630
+ GCC_except_table8701
+ GCC_except_table8746
+ GCC_except_table8794
+ GCC_except_table8823
+ GCC_except_table8828
+ GCC_except_table8830
+ GCC_except_table8832
+ GCC_except_table8865
+ GCC_except_table8997
+ GCC_except_table9005
+ GCC_except_table9010
+ GCC_except_table9025
+ GCC_except_table9033
+ GCC_except_table9077
+ GCC_except_table9228
+ GCC_except_table9232
+ GCC_except_table9234
+ GCC_except_table9272
+ GCC_except_table9275
+ GCC_except_table9282
+ GCC_except_table9285
+ GCC_except_table9533
+ GCC_except_table9543
+ GCC_except_table9601
+ GCC_except_table9688
+ GCC_except_table9693
+ GCC_except_table9935
+ _OBJC_CLASS_$_AMSAccountCachedServerData
+ _OBJC_CLASS_$_AMSAccountIdentity
+ _OBJC_IVAR_$_ICDefaults._lock
+ _OBJC_IVAR_$_ICMusicSubscriptionStatus._ageCategory
+ _OBJC_IVAR_$_ICUserIdentityProperties._ageCategory
+ __OBJC_$_CLASS_METHODS_ICMusicSubscriptionStatusRequestOperation
+ ___118-[ICMusicSubscriptionStatusController setSubscriptionStatusFromResponsePayload:forUserIdentity:withCompletionHandler:]_block_invoke_3
+ ___151-[ICMusicSubscriptionStatusRequestOperation _performSubscriptionStatusURLRequestAndAgeCategoryLoadWithRequestContext:subscriptionStatusURL:completion:]_block_invoke
+ ___151-[ICMusicSubscriptionStatusRequestOperation _performSubscriptionStatusURLRequestAndAgeCategoryLoadWithRequestContext:subscriptionStatusURL:completion:]_block_invoke_2
+ ___166-[ICMusicSubscriptionStatusRequestOperation _performSubscriptionStatusURLRequestWithRequestContext:subscriptionStatusURL:ageCategory:allowsAuthentication:completion:]_block_invoke
+ ___74-[ACAccount(ICAccountAdditions) ic_loadAgeCategoryWithTimeout:completion:]_block_invoke
+ ___74-[ACAccount(ICAccountAdditions) ic_loadAgeCategoryWithTimeout:completion:]_block_invoke_2
+ ___74-[ACAccount(ICAccountAdditions) ic_loadAgeCategoryWithTimeout:completion:]_block_invoke_3
+ ___89+[ICMusicSubscriptionStatusRequestOperation loadAgeCategoryForRequestContext:completion:]_block_invoke
+ ___block_descriptor_100_e8_32s40s48s56s64s72bs80bs_e58_v32?0"ICMusicSubscriptionStatusResponse"8q16"NSError"24l
+ ___block_descriptor_32_e50_v24?0"<AMSAccountCachedServerBool>"8"NSError"16l
+ ___block_descriptor_40_e8_32s_e50_v24?0"<AMSAccountCachedServerBool>"8"NSError"16l
+ ___block_descriptor_48_e8_32bs_e55_v24?0"ICMusicSubscriptionStatusResponse"8"NSError"16l
+ ___block_descriptor_48_e8_32s40bs_e20_v24?0q8"NSError"16l
+ ___block_descriptor_48_e8_32s40s_e20_"AMSPromise"16?0Q8l
+ ___block_descriptor_64_e8_32s40s48s56bs_e8_v16?0q8l
+ ___block_descriptor_72_e8_32s40s48s56bs_e20_v20?0B8"NSError"12l
+ ___block_descriptor_73_e8_32s40s48s56bs_e35_v24?0"ICURLResponse"8"NSError"16l
+ _objc_msgSend$_performSubscriptionStatusURLRequestAndAgeCategoryLoadWithRequestContext:subscriptionStatusURL:completion:
+ _objc_msgSend$_performSubscriptionStatusURLRequestWithRequestContext:subscriptionStatusURL:ageCategory:allowsAuthentication:completion:
+ _objc_msgSend$ageCategory
+ _objc_msgSend$boolForKey:accountID:updateBlock:
+ _objc_msgSend$cachedAgeCategoryByDSID
+ _objc_msgSend$cancelUpdatesForToken:
+ _objc_msgSend$ic_ageCategory
+ _objc_msgSend$ic_loadAgeCategoryWithTimeout:completion:
+ _objc_msgSend$initWithDSID:altDSID:
+ _objc_msgSend$initWithPropertyListRepresentation:ageCategory:
+ _objc_msgSend$initWithResponseDictionary:ageCategory:
+ _objc_msgSend$initWithResponseDictionary:expirationDate:ageCategory:
+ _objc_msgSend$loadAgeCategoryForRequestContext:completion:
+ _objc_msgSend$promiseWithAll:timeout:
+ _objc_msgSend$setAgeCategory:
+ _objc_msgSend$setCachedAgeCategory:forDSID:
+ _objc_msgSend$setCachedAgeCategoryByDSID:
- -[ICDefaults cachedU18MinorAccountStatus]
- -[ICDefaults setCachedU18MinorAccountStatus:]
- -[ICMusicSubscriptionStatusRequestOperation _performSubscriptionStatusURLRequestWithRequestContext:subscriptionStatusURL:allowsAuthentication:completion:]
- -[ICMutableMusicSubscriptionStatus setMinorAccountHolder:]
- -[ICMutableUserIdentityProperties setU18MinorAccount:]
- -[ICUserProfileStore _loadHomeMemberRestrictionsIfNeededForStoreUpdate:]
- -[ICUserProfileStore allowsExplicitContentForHomeMemberIdentifier:]
- GCC_except_table2290
- GCC_except_table2306
- GCC_except_table2355
- GCC_except_table2363
- GCC_except_table2370
- GCC_except_table2398
- GCC_except_table2413
- GCC_except_table2418
- GCC_except_table2425
- GCC_except_table2428
- GCC_except_table2441
- GCC_except_table2537
- GCC_except_table2577
- GCC_except_table2608
- GCC_except_table2968
- GCC_except_table3020
- GCC_except_table3184
- GCC_except_table3201
- GCC_except_table3214
- GCC_except_table3238
- GCC_except_table3248
- GCC_except_table3347
- GCC_except_table3626
- GCC_except_table3632
- GCC_except_table3635
- GCC_except_table3650
- GCC_except_table3661
- GCC_except_table3680
- GCC_except_table3720
- GCC_except_table3736
- GCC_except_table3849
- GCC_except_table4010
- GCC_except_table4177
- GCC_except_table4220
- GCC_except_table4320
- GCC_except_table4330
- GCC_except_table4332
- GCC_except_table4334
- GCC_except_table4347
- GCC_except_table4351
- GCC_except_table4366
- GCC_except_table4370
- GCC_except_table4549
- GCC_except_table4602
- GCC_except_table4606
- GCC_except_table4609
- GCC_except_table4678
- GCC_except_table4720
- GCC_except_table4724
- GCC_except_table4726
- GCC_except_table4793
- GCC_except_table4870
- GCC_except_table5032
- GCC_except_table5101
- GCC_except_table5182
- GCC_except_table5342
- GCC_except_table5599
- GCC_except_table5705
- GCC_except_table5752
- GCC_except_table5776
- GCC_except_table5817
- GCC_except_table5818
- GCC_except_table5893
- GCC_except_table5911
- GCC_except_table6171
- GCC_except_table6179
- GCC_except_table6187
- GCC_except_table6198
- GCC_except_table6199
- GCC_except_table6200
- GCC_except_table6201
- GCC_except_table6202
- GCC_except_table6212
- GCC_except_table6217
- GCC_except_table6228
- GCC_except_table6244
- GCC_except_table6246
- GCC_except_table6261
- GCC_except_table6271
- GCC_except_table6305
- GCC_except_table6348
- GCC_except_table6355
- GCC_except_table6356
- GCC_except_table6416
- GCC_except_table6419
- GCC_except_table6439
- GCC_except_table6462
- GCC_except_table6467
- GCC_except_table6476
- GCC_except_table6604
- GCC_except_table6819
- GCC_except_table7000
- GCC_except_table7004
- GCC_except_table7006
- GCC_except_table7033
- GCC_except_table7079
- GCC_except_table7253
- GCC_except_table7385
- GCC_except_table7505
- GCC_except_table7519
- GCC_except_table7546
- GCC_except_table7623
- GCC_except_table7638
- GCC_except_table7661
- GCC_except_table7672
- GCC_except_table7715
- GCC_except_table7716
- GCC_except_table7717
- GCC_except_table7718
- GCC_except_table7719
- GCC_except_table7760
- GCC_except_table7778
- GCC_except_table7830
- GCC_except_table7833
- GCC_except_table7844
- GCC_except_table7853
- GCC_except_table7900
- GCC_except_table8002
- GCC_except_table8035
- GCC_except_table8101
- GCC_except_table8523
- GCC_except_table8527
- GCC_except_table8531
- GCC_except_table8553
- GCC_except_table8560
- GCC_except_table8573
- GCC_except_table8578
- GCC_except_table8613
- GCC_except_table8616
- GCC_except_table8687
- GCC_except_table8732
- GCC_except_table8780
- GCC_except_table8809
- GCC_except_table8814
- GCC_except_table8816
- GCC_except_table8818
- GCC_except_table8851
- GCC_except_table8983
- GCC_except_table8991
- GCC_except_table8996
- GCC_except_table9011
- GCC_except_table9019
- GCC_except_table9063
- GCC_except_table9214
- GCC_except_table9218
- GCC_except_table9220
- GCC_except_table9258
- GCC_except_table9261
- GCC_except_table9268
- GCC_except_table9271
- GCC_except_table9519
- GCC_except_table9529
- GCC_except_table9587
- GCC_except_table9674
- GCC_except_table9679
- GCC_except_table9919
- _ICUserProfileStoreHomeMemberRestrictionsDidChangeNotification
- _OBJC_IVAR_$_ICMusicSubscriptionStatus._isMinorAccountHolder
- _OBJC_IVAR_$_ICUserIdentityProperties._u18MinorAccount
- _OBJC_IVAR_$_ICUserProfileStore._allowsExplicitContentByHomeMemberIdentifier
- _OBJC_IVAR_$_ICUserProfileStore._hasRequestedHomeMemberRestrictions
- _OBJC_IVAR_$_ICUserProfileStore._homeMemberRestrictionsFetchGeneration
- _OBJC_IVAR_$_ICUserProfileStore._lastHomeMemberRestrictionsFetchFailed
- ___154-[ICMusicSubscriptionStatusRequestOperation _performSubscriptionStatusURLRequestWithRequestContext:subscriptionStatusURL:allowsAuthentication:completion:]_block_invoke
- ___block_descriptor_100_e8_32s40s48s56s64s72bs80bs_e55_v24?0"ICMusicSubscriptionStatusResponse"8"NSError"16l
- ___block_descriptor_65_e8_32s40s48s56bs_e35_v24?0"ICURLResponse"8"NSError"16l
- _objc_msgSend$_loadHomeMemberRestrictionsIfNeededForStoreUpdate:
- _objc_msgSend$_performSubscriptionStatusURLRequestWithRequestContext:subscriptionStatusURL:allowsAuthentication:completion:
- _objc_msgSend$cachedU18MinorAccountStatus
- _objc_msgSend$ic_isU18MinorAccount
- _objc_msgSend$setU18MinorAccount:
CStrings:
+ "<%@ %p statusType:%@, matchEnabled=%@, carrierBundlingStatusType:%@, reasonType:%@, sourceType:%@%@, capabilities:%@, ageCategory:%ld, eligibleOffers:[%@], isAutoRenewEnabled:%@, isInFreePeriod:%@, isInFreeTrial:%@, isEligibleForFreeTrial:%@, initialPurchaseTimestamp:%@, serviceBeginsTimestamp:%@, studentExpirationDate:%@, studentVerifier:%@, studentVerificationId:%@, partner:%@>"
+ "@\"AMSPromise\"16@?0Q8"
+ "Caching age category %ld for account %{public}@"
+ "Failed to load age category values from account %{public}@. err=%{public}@ error=%{public}@"
+ "ICDefaultsKeyCachedAgeCategoryByDSID"
+ "Not loading age category because there is no store account for %{public}@. err=%{public}@"
+ "ageCategory"
+ "v24@?0@\"<AMSAccountCachedServerBool>\"8@\"NSError\"16"
+ "v24@?0q8@\"NSError\"16"
+ "v32@?0@\"ICMusicSubscriptionStatusResponse\"8q16@\"NSError\"24"
- "<%@ %p statusType:%@, matchEnabled=%@, carrierBundlingStatusType:%@, reasonType:%@, sourceType:%@%@, capabilities:%@, eligibleOffers:[%@], isAutoRenewEnabled:%@, isInFreePeriod:%@, isInFreeTrial:%@, isEligibleForFreeTrial:%@, initialPurchaseTimestamp:%@, serviceBeginsTimestamp:%@, studentExpirationDate:%@, studentVerifier:%@, studentVerificationId:%@, partner:%@>"
- "ICDefaultsKeyCachedU18MinorAccountStatus"
- "ICUserProfileStoreHomeMemberRestrictionsDidChangeNotification"
- "isMinorAccountHolder"
- "u18MinorAccount"
```
