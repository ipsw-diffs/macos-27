## Home

> `/System/iOSSupport/System/Library/PrivateFrameworks/Home.framework/Versions/A/Home`

```diff

-1284.3.8.4.1
-  __TEXT.__text: 0x39c61c
-  __TEXT.__objc_methlist: 0x2cd7c
-  __TEXT.__const: 0x54f0
+1284.3.8.4.103
+  __TEXT.__text: 0x3a02f4
+  __TEXT.__objc_methlist: 0x2d054
+  __TEXT.__const: 0x5500
   __TEXT.__swift5_typeref: 0x293e
-  __TEXT.__oslogstring: 0x1cab5
+  __TEXT.__oslogstring: 0x1d78a
   __TEXT.__swift5_reflstr: 0xd83
   __TEXT.__swift5_assocty: 0x2e8
   __TEXT.__swift5_fieldmd: 0x1108

   __TEXT.__swift5_protos: 0x40
   __TEXT.__swift5_proto: 0x24c
   __TEXT.__swift5_types: 0x188
-  __TEXT.__cstring: 0x34fcb
+  __TEXT.__cstring: 0x35462
   __TEXT.__swift5_capture: 0xf6c
   __TEXT.__swift_as_entry: 0x21c
   __TEXT.__swift_as_ret: 0x1e0
   __TEXT.__swift_as_cont: 0x458
   __TEXT.__swift5_mpenum: 0x10
-  __TEXT.__gcc_except_tab: 0x4b98
+  __TEXT.__gcc_except_tab: 0x4c34
   __TEXT.__ustring: 0x72
-  __TEXT.__unwind_info: 0x11a50
+  __TEXT.__unwind_info: 0x11b70
   __TEXT.__eh_frame: 0x6910
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x111a0
-  __DATA_CONST.__objc_classlist: 0x1858
+  __DATA_CONST.__const: 0x11230
+  __DATA_CONST.__objc_classlist: 0x1860
   __DATA_CONST.__objc_catlist: 0x438
   __DATA_CONST.__objc_protolist: 0x910
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x12e30
+  __DATA_CONST.__objc_selrefs: 0x13000
   __DATA_CONST.__objc_protorefs: 0x3e8
-  __DATA_CONST.__objc_superrefs: 0x1300
-  __DATA_CONST.__objc_arraydata: 0x3e0
-  __DATA_CONST.__got: 0x3160
-  __AUTH_CONST.__const: 0xf550
-  __AUTH_CONST.__cfstring: 0x27640
-  __AUTH_CONST.__objc_const: 0x4c8f0
+  __DATA_CONST.__objc_superrefs: 0x1308
+  __DATA_CONST.__objc_arraydata: 0x3e8
+  __DATA_CONST.__got: 0x3170
+  __AUTH_CONST.__const: 0xf650
+  __AUTH_CONST.__cfstring: 0x279a0
+  __AUTH_CONST.__objc_const: 0x4cad8
   __AUTH_CONST.__objc_intobj: 0x2388
   __AUTH_CONST.__objc_arrayobj: 0x270
   __AUTH_CONST.__objc_doubleobj: 0x170
   __AUTH_CONST.__objc_floatobj: 0x50
   __AUTH_CONST.__objc_dictobj: 0x28
-  __AUTH_CONST.__auth_got: 0x2120
-  __AUTH.__objc_data: 0xa138
+  __AUTH_CONST.__auth_got: 0x2130
+  __AUTH.__objc_data: 0xa188
   __AUTH.__data: 0x1250
-  __DATA.__objc_ivar: 0x1574
+  __DATA.__objc_ivar: 0x1578
   __DATA.__data: 0x74f0
   __DATA.__objc_stublist: 0x10
-  __DATA.__bss: 0x38d0
+  __DATA.__bss: 0x38e0
   __DATA.__common: 0x120
-  __DATA_DIRTY.__objc_ivar: 0xcf0
+  __DATA_DIRTY.__objc_ivar: 0xcf8
   __DATA_DIRTY.__objc_data: 0x67f0
   __DATA_DIRTY.__data: 0xee8
-  __DATA_DIRTY.__bss: 0x1da0
+  __DATA_DIRTY.__bss: 0x1dc0
   __DATA_DIRTY.__common: 0x60
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 21121
-  Symbols:   37883
-  CStrings:  8463
+  Functions: 21198
+  Symbols:   38029
+  CStrings:  8526
 
Symbols:
+ +[HFSiriUtilities _homeIdentifierStoredForKey:home:]
+ +[HFSiriUtilities _setHomeIdentifierStored:forKey:home:]
+ +[HFSiriUtilities canShowSiriEnabledSettingForAccessory:]
+ +[HFSiriUtilities clearHasTappedUpsellBannerInHome:]
+ +[HFSiriUtilities hasHomePodEligibleForLinwoodUpgradeOnboardingInHome:]
+ +[HFSiriUtilities hasTappedUpsellBannerInHome:]
+ +[HFSiriUtilities hubForSidekickAccessory:]
+ +[HFSiriUtilities hubHasLinwoodEnabledForAccessory:]
+ +[HFSiriUtilities isFindMyMeDevice]
+ +[HFSiriUtilities isLinwoodCapable]
+ +[HFSiriUtilities isLinwoodEnabled]
+ +[HFSiriUtilities isLinwoodSupportedForAccessories:]
+ +[HFSiriUtilities isLinwoodSupportedForAccessory:]
+ +[HFSiriUtilities isLinwoodSupportedHardwareForAccessory:]
+ +[HFSiriUtilities isSidekickAccessory:]
+ +[HFSiriUtilities isSiriEnabledForAccessory:]
+ +[HFSiriUtilities isSiriEnabledForSettingsVendor:]
+ +[HFSiriUtilities linwoodAvailabilityForAccessories:]
+ +[HFSiriUtilities linwoodEnabledOverride]
+ +[HFSiriUtilities linwoodRequiresConfigurationForAccessories:]
+ +[HFSiriUtilities linwoodRequiresConfigurationForAccessory:]
+ +[HFSiriUtilities linwoodRequiresSoftwareUpdateForAccessories:]
+ +[HFSiriUtilities linwoodRequiresSoftwareUpdateForAccessory:]
+ +[HFSiriUtilities meetsMinimumVersion]
+ +[HFSiriUtilities representativeAccessoryForAccessories:]
+ +[HFSiriUtilities setFindMyMeDevice:]
+ +[HFSiriUtilities setHasTappedUpsellBannerInHome:]
+ +[HFSiriUtilities setLinwoodEnabled:forAccessory:]
+ +[HFSiriUtilities setLinwoodEnabledOverride:]
+ +[HFSiriUtilities setSiriEnabled:forAccessory:]
+ +[HFSiriUtilities shouldDisableSidekickSiriSettingsForAccessory:]
+ +[HFSiriUtilities shouldHideSettingAtKeyPath:whileSiriIsOffForSettingsVendor:]
+ +[HFUserNotificationServiceTopic _siriTopic]
+ -[HFAccessorySettingItem _shouldDisableLinwoodWithReasons:]
+ -[HFAccessorySettingSiriGeneralAdapter .cxx_destruct]
+ -[HFAccessorySettingSiriGeneralAdapter _accessory]
+ -[HFAccessorySettingSiriGeneralAdapter _isGeneralKeyPath:]
+ -[HFAccessorySettingSiriGeneralAdapter _isLinwoodAvailableForAccessory:]
+ -[HFAccessorySettingSiriGeneralAdapter handleButtonPressForEntity:]
+ -[HFAccessorySettingSiriGeneralAdapter inProgressButtonPressFutureForEntity:]
+ -[HFAccessorySettingSiriGeneralAdapter inProgressButtonPressFutureForKeyPath:]
+ -[HFAccessorySettingSiriGeneralAdapter inProgressGeneralChangeFuture]
+ -[HFAccessorySettingSiriGeneralAdapter initWithHomeKitSettingsVendor:keyPaths:mode:updateHandler:]
+ -[HFAccessorySettingSiriGeneralAdapter initWithHomeKitSettingsVendor:mode:]
+ -[HFAccessorySettingSiriGeneralAdapter setInProgressGeneralChangeFuture:]
+ -[HFAccessorySettingSiriGeneralAdapter shouldShowSettingsEntity:]
+ -[HFAccessorySettingSiriGeneralAdapter supportButtonPressForEntity:]
+ -[HFHomeKitAccessorySettingsItemProvider _applySidekickDisableLogicForAccessory:]
+ -[HFHomeKitAccessorySettingsItemProvider _isSidekickSiriSettingKeyPath:]
+ -[HFHomeKitAccessorySettingsItemProvider _sidekickSiriSettingItemsExist]
+ -[HFHomeKitAccessorySettingsItemProvider _subscribeToSidekickHubLinwoodSettingIfNeeded]
+ -[HFHomeKitAccessorySettingsItemProvider _unsubscribeFromSidekickHub:]
+ -[HFHomeKitAccessorySettingsItemProvider dealloc]
+ -[HFHomeKitAccessorySettingsItemProvider pendingHubLinwoodEnabled]
+ -[HFHomeKitAccessorySettingsItemProvider setPendingHubLinwoodEnabled:]
+ -[HFHomeKitAccessorySettingsItemProvider setSubscribedSidekickHubIdentifier:]
+ -[HFHomeKitAccessorySettingsItemProvider subscribedSidekickHubIdentifier]
+ -[HMHome(Additions) hf_hasOwnerAcknowledgedHomePodUpdateOnboarding]
+ -[HMHome(Additions) hf_setOwnerAcknowledgedHomePodUpdateOnboardingWithCompletion:]
+ -[HMHome(HFUserNotificationTopics) hf_showsSiriSettingsTopic]
+ GCC_except_table348
+ GCC_except_table425
+ GCC_except_table441
+ GCC_except_table442
+ GCC_except_table447
+ GCC_except_table454
+ GCC_except_table455
+ GCC_except_table463
+ GCC_except_table465
+ GCC_except_table476
+ GCC_except_table477
+ GCC_except_table482
+ GCC_except_table487
+ GCC_except_table494
+ GCC_except_table495
+ _AFIsLinwoodCapableIgnoringUserSetting
+ _AFIsLinwoodEnabled
+ _HFAccessorySettingAdapterIdentifierSiriGeneral
+ _HFForceLinwoodHomePodUpgradeOnboarding
+ _HFForceLinwoodHomePodUpgradeOnboardingKey
+ _HFHomePodMediaAccessorySettingKeyPathSiriEnabled
+ _HFPendingSiriEnabledWriteKey
+ _HFPendingSiriEnabledWrites
+ _HMFProductInfoLotusCOSVersion
+ _OBJC_CLASS_$_HFAccessorySettingSiriGeneralAdapter
+ _OBJC_IVAR_$_HFAccessorySettingSiriGeneralAdapter._inProgressGeneralChangeFuture
+ _OBJC_METACLASS_$_HFAccessorySettingSiriGeneralAdapter
+ __OBJC_$_INSTANCE_METHODS_HFAccessorySettingSiriGeneralAdapter
+ __OBJC_$_INSTANCE_VARIABLES_HFAccessorySettingSiriGeneralAdapter
+ __OBJC_$_PROP_LIST_HFAccessorySettingSiriGeneralAdapter
+ __OBJC_CLASS_PROTOCOLS_$_HFAccessorySettingSiriGeneralAdapter
+ __OBJC_CLASS_RO_$_HFAccessorySettingSiriGeneralAdapter
+ __OBJC_METACLASS_RO_$_HFAccessorySettingSiriGeneralAdapter
+ ___44+[HFUserNotificationServiceTopic _siriTopic]_block_invoke_2
+ ___47+[HFSiriUtilities setSiriEnabled:forAccessory:]_block_invoke
+ ___52+[HFSiriUtilities isLinwoodSupportedForAccessories:]_block_invoke
+ ___57+[HFSiriUtilities representativeAccessoryForAccessories:]_block_invoke
+ ___57+[HFSiriUtilities representativeAccessoryForAccessories:]_block_invoke_2
+ ___62+[HFSiriUtilities linwoodRequiresConfigurationForAccessories:]_block_invoke
+ ___63+[HFSiriUtilities linwoodRequiresSoftwareUpdateForAccessories:]_block_invoke
+ ___70-[HFHomeKitAccessorySettingsItemProvider _unsubscribeFromSidekickHub:]_block_invoke
+ ___72-[HFHomeKitAccessorySettingsItemProvider _sidekickSiriSettingItemsExist]_block_invoke
+ ___81-[HFHomeKitAccessorySettingsItemProvider _applySidekickDisableLogicForAccessory:]_block_invoke
+ ___82-[HMHome(Additions) hf_setOwnerAcknowledgedHomePodUpdateOnboardingWithCompletion:]_block_invoke
+ ___87-[HFHomeKitAccessorySettingsItemProvider _subscribeToSidekickHubLinwoodSettingIfNeeded]_block_invoke
+ ___HFPendingSiriEnabledWrites_block_invoke
+ ___block_descriptor_40_e8_32s_e39_B16?0"HFHomeKitAccessorySettingItem"8ls32l8
+ ___block_descriptor_41_e8_32s_e39_v16?0"HFHomeKitAccessorySettingItem"8ls32l8
+ ___block_descriptor_57_e8_32s40s48s_e20_v24?08"NSError"16ls32l8s40l8s48l8
+ __findMyMeDevice
+ __linwoodEnabledOverride
+ _objc_msgSend$_accessory
+ _objc_msgSend$_applySidekickDisableLogicForAccessory:
+ _objc_msgSend$_homeIdentifierStoredForKey:home:
+ _objc_msgSend$_isGeneralKeyPath:
+ _objc_msgSend$_isLinwoodAvailableForAccessory:
+ _objc_msgSend$_isSidekickSiriSettingKeyPath:
+ _objc_msgSend$_setHomeIdentifierStored:forKey:home:
+ _objc_msgSend$_shouldDisableLinwoodWithReasons:
+ _objc_msgSend$_sidekickSiriSettingItemsExist
+ _objc_msgSend$_siriTopic
+ _objc_msgSend$_subscribeToSidekickHubLinwoodSettingIfNeeded
+ _objc_msgSend$_unsubscribeFromSidekickHub:
+ _objc_msgSend$accessoryWithIdsIdentifier:
+ _objc_msgSend$canShowSiriEnabledSettingForAccessory:
+ _objc_msgSend$groupKeyPath
+ _objc_msgSend$hasOwnerAcknowledgedHomePodSiriOnboarding
+ _objc_msgSend$hf_hasOwnerAcknowledgedHomePodUpdateOnboarding
+ _objc_msgSend$hf_showsSiriSettingsTopic
+ _objc_msgSend$hf_unsubscribeToAccessorySettingsWithHomeIdentifier:accessoryIdentifier:keyPaths:completionHandler:
+ _objc_msgSend$hubForSidekickAccessory:
+ _objc_msgSend$hubHasLinwoodEnabledForAccessory:
+ _objc_msgSend$inProgressButtonPressFutureForKeyPath:
+ _objc_msgSend$inProgressGeneralChangeFuture
+ _objc_msgSend$isFindMyMeDevice
+ _objc_msgSend$isLinwoodCapable
+ _objc_msgSend$isLinwoodEnabled
+ _objc_msgSend$isLinwoodSupportedForAccessories:
+ _objc_msgSend$isLinwoodSupportedForAccessory:
+ _objc_msgSend$isLinwoodSupportedHardwareForAccessory:
+ _objc_msgSend$isSidekickAccessory:
+ _objc_msgSend$isSiriEnabledForAccessory:
+ _objc_msgSend$isSiriEnabledForSettingsVendor:
+ _objc_msgSend$linwoodRequiresConfigurationForAccessories:
+ _objc_msgSend$linwoodRequiresConfigurationForAccessory:
+ _objc_msgSend$linwoodRequiresSoftwareUpdateForAccessories:
+ _objc_msgSend$linwoodRequiresSoftwareUpdateForAccessory:
+ _objc_msgSend$meetsMinimumVersion
+ _objc_msgSend$pendingHubLinwoodEnabled
+ _objc_msgSend$representativeAccessoryForAccessories:
+ _objc_msgSend$sessionHubIdentifier
+ _objc_msgSend$setHasOwnerAcknowledgedHomePodSiriOnboardingWithCompletionHandler:
+ _objc_msgSend$setInProgressGeneralChangeFuture:
+ _objc_msgSend$setPendingHubLinwoodEnabled:
+ _objc_msgSend$setSiriEnabled:forAccessory:
+ _objc_msgSend$setSubscribedSidekickHubIdentifier:
+ _objc_msgSend$shouldDisableSidekickSiriSettingsForAccessory:
+ _objc_msgSend$shouldHideSettingAtKeyPath:whileSiriIsOffForSettingsVendor:
+ _objc_msgSend$stringArrayForKey:
+ _objc_msgSend$subscribedSidekickHubIdentifier
+ _objc_msgSend$supportsSiriAI
- GCC_except_table345
- GCC_except_table422
- GCC_except_table432
- GCC_except_table436
- GCC_except_table444
- GCC_except_table445
- GCC_except_table449
- GCC_except_table459
- GCC_except_table460
- GCC_except_table473
- GCC_except_table474
- GCC_except_table478
- GCC_except_table479
- GCC_except_table488
- GCC_except_table489
CStrings:
+ "-[HFAccessorySettingSiriGeneralAdapter initWithHomeKitSettingsVendor:keyPaths:mode:updateHandler:]"
+ "B16@?0@\"HFHomeKitAccessorySettingItem\"8"
+ "Failed to set owner has acknowledged HomePod Siri onboarding. Error: %@"
+ "Feature flag not enabled."
+ "HFAccessorySettingSiriGeneralAdapter.m"
+ "HFAnalyticsImproveSiriAndAppleIntelligenceSetting_Title"
+ "HFSensitiveStrings-LinwoodHomePod"
+ "HFSiriTurnOffSiri"
+ "HFSiriTurnOnSiri"
+ "HFSiriUpsellBannerTappedHomeIdentifiers"
+ "HFSiriUtilities"
+ "HFUserNotificationServiceTopicName_Siri"
+ "Has owner acknowledged HomePod update onboarding: %{BOOL}d"
+ "Home.HomeSettings.Siri"
+ "Linwood initial setup has not been completed by the home owner."
+ "Linwood setting not found for accessory: %@"
+ "Linwood should be disabled due to current user is not an administrator"
+ "Linwood should be disabled due to device not supporting it"
+ "Linwood should be disabled due to owner's device not running the minimum OS version"
+ "No media profile for accessory: %@"
+ "No settings value manager for accessory: %@"
+ "Setting owner acknowledged HomePod update onboarding to true"
+ "Siri enabled setting not found for accessory: %@"
+ "Siri is turned off."
+ "SiriGeneralAdapter"
+ "The Siri AI toggle is no longer shown."
+ "The Siri General Adapter is only used on the Controller"
+ "Turning Siri on or off is not supported for this device."
+ "Turning Siri on or off is not supported from the Home app for Apple TV."
+ "[HFHomeKitAccessorySettingsItemProvider-_applySidekickDisableLogicForAccessory] Using pending hub Linwood value: %{BOOL}d"
+ "[HFHomeKitAccessorySettingsItemProvider-_applySidekickDisableLogicForAccessory] shouldDisable: %{BOOL}d"
+ "[HFHomeKitAccessorySettingsItemProvider-dealloc] Unsubscribing from Sidekick hub %{public}@"
+ "[HFHomeKitAccessorySettingsItemProvider-updateSettings] Siri setting items not ready yet, skipping Sidekick logic"
+ "[HFHomeKitAccessorySettingsItemProvider] %{public}@ is already OFF, skipping update"
+ "[HFHomeKitAccessorySettingsItemProvider] Already subscribed to hub.name: %{private}@ | hub.uniqueIdentifier: %{public}@, skipping"
+ "[HFHomeKitAccessorySettingsItemProvider] Error subscribing to hub Linwood setting: %{public}@"
+ "[HFHomeKitAccessorySettingsItemProvider] Error unsubscribing from old hub: %{public}@"
+ "[HFHomeKitAccessorySettingsItemProvider] Error updating %{public}@ to OFF: %{public}@"
+ "[HFHomeKitAccessorySettingsItemProvider] Sidekick has no hub, unsubscribing from old hub %{public}@"
+ "[HFHomeKitAccessorySettingsItemProvider] Sidekick hub changed, unsubscribing from old hub %{public}@"
+ "[HFHomeKitAccessorySettingsItemProvider] Subscribing to Sidekick hub Linwood setting for hub.name: %{private}@ | hub.uniqueIdentifier: %{public}@"
+ "[HFHomeKitAccessorySettingsItemProvider] Successfully subscribed to hub.name: %{private}@ | hub.uniqueIdentifier: %{public}@"
+ "[HFHomeKitAccessorySettingsItemProvider] Updating %{public}@ to OFF"
+ "[HFSiriUtilities-hasHomePodEligibleForLinwoodUpgradeOnboardingInHome]: eligible:%{BOOL}d | homePods:%lu"
+ "[HFSiriUtilities-hubForSidekickAccessory]: Accessory has no SiriEndpointProfile"
+ "[HFSiriUtilities-hubForSidekickAccessory]: Accessory has no sessionHubIdentifier (no hub connected)"
+ "[HFSiriUtilities-hubForSidekickAccessory]: Accessory is nil"
+ "[HFSiriUtilities-hubForSidekickAccessory]: Hub accessory not found for IDS identifier %{public}@"
+ "[HFSiriUtilities-hubHasLinwoodEnabledForAccessory]: hub.name: %{private}@ | hub.uniqueIdentifier: %{public}@ has Linwood enabled: %{BOOL}d"
+ "[HFSiriUtilities-isLinwoodCapable]: %{BOOL}d"
+ "[HFSiriUtilities-isLinwoodEnabled]: %{BOOL}d"
+ "[HFSiriUtilities-isSiriEnabledForAccessory]: name:%{private}@ | uniqueIdentifier:%{public}@ | siriEnabled:%{BOOL}d"
+ "[HFSiriUtilities-meetsMinimumVersion]: %{BOOL}d (OS version: %ld.%ld)"
+ "[HFSiriUtilities-setLinwoodEnabled]: No media profile | name:%{private}@ | uniqueIdentifier:%{public}@"
+ "[HFSiriUtilities-setLinwoodEnabled]: No value manager | name:%{private}@ | uniqueIdentifier:%{public}@"
+ "[HFSiriUtilities-setLinwoodEnabled]: Setting not found | name:%{private}@ | uniqueIdentifier:%{public}@"
+ "[HFSiriUtilities-setLinwoodEnabled]: Writing %{BOOL}d | name:%{private}@ | uniqueIdentifier:%{public}@"
+ "[HFSiriUtilities-setSiriEnabled]: Setting unavailable | hasMediaProfile:%{BOOL}d | hasValueManager:%{BOOL}d | name:%{private}@ | uniqueIdentifier:%{public}@"
+ "[HFSiriUtilities-setSiriEnabled]: Write of %{BOOL}d failed | name:%{private}@ | uniqueIdentifier:%{public}@ | error:%{public}@"
+ "[HFSiriUtilities-setSiriEnabled]: Writing %{BOOL}d | name:%{private}@ | uniqueIdentifier:%{public}@"
+ "[HFSiriUtilities-shouldDisablePersonalContentToggleForAccessory]: Mac | name:%{private}@ | uniqueIdentifier:%{public}@ | shouldDisable:%{BOOL}d"
+ "forceLinwoodHomePodUpgradeOnboarding"
+ "root.siri."
+ "root.siri.siriEnabled"
+ "siri"
- "HomePod Siri Preview is not supported in this configuration."
- "[HFSiriUtilities-isLinwoodEnabledForAccessory]: HomePod Linwood not supported on this train, returning NO | name:%{private}@ | uniqueIdentifier:%{public}@"
```
