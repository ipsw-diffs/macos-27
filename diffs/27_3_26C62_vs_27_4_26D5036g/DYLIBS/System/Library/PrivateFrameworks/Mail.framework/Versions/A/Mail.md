## Mail

> `/System/Library/PrivateFrameworks/Mail.framework/Versions/A/Mail`

```diff

-3901.300.60.1.1
-  __TEXT.__text: 0xab6d50
-  __TEXT.__objc_methlist: 0x1a134
-  __TEXT.__gcc_except_tab: 0x4d4c8
-  __TEXT.__const: 0x62b59
-  __TEXT.__cstring: 0x33894
-  __TEXT.__oslogstring: 0x245c9
+3901.400.22.0.0
+  __TEXT.__text: 0xae7a90
+  __TEXT.__objc_methlist: 0x1a52c
+  __TEXT.__const: 0x636c9
+  __TEXT.__cstring: 0x337c4
+  __TEXT.__gcc_except_tab: 0x4de20
+  __TEXT.__oslogstring: 0x24f49
   __TEXT.__ustring: 0x44
-  __TEXT.__swift5_typeref: 0xf3aa
-  __TEXT.__constg_swiftt: 0xc750
-  __TEXT.__swift5_reflstr: 0xf0e0
-  __TEXT.__swift5_fieldmd: 0x13ff8
-  __TEXT.__swift5_builtin: 0xca8
-  __TEXT.__swift5_assocty: 0x1ca8
-  __TEXT.__swift5_proto: 0x23c4
-  __TEXT.__swift5_types: 0x1620
-  __TEXT.__swift5_capture: 0x2a2cc
-  __TEXT.__swift5_mpenum: 0x774
-  __TEXT.__swift5_protos: 0x7c
-  __TEXT.__unwind_info: 0x2fec8
-  __TEXT.__eh_frame: 0x16c64
+  __TEXT.__swift5_typeref: 0xf80a
+  __TEXT.__constg_swiftt: 0xc9ec
+  __TEXT.__swift5_reflstr: 0xf2f0
+  __TEXT.__swift5_fieldmd: 0x14344
+  __TEXT.__swift5_builtin: 0xcbc
+  __TEXT.__swift5_assocty: 0x1d08
+  __TEXT.__swift5_proto: 0x2408
+  __TEXT.__swift5_types: 0x165c
+  __TEXT.__swift5_capture: 0x2b4e8
+  __TEXT.__swift5_mpenum: 0x77c
+  __TEXT.__swift5_protos: 0x80
+  __TEXT.__unwind_info: 0x30e40
+  __TEXT.__eh_frame: 0x16e30
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x11938
-  __DATA_CONST.__objc_classlist: 0xe10
+  __DATA_CONST.__const: 0x11960
+  __DATA_CONST.__objc_classlist: 0xe40
   __DATA_CONST.__objc_catlist: 0x68
-  __DATA_CONST.__objc_protolist: 0x5c0
+  __DATA_CONST.__objc_protolist: 0x5d0
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x10
-  __DATA_CONST.__objc_selrefs: 0xe538
-  __DATA_CONST.__objc_protorefs: 0x1e0
+  __DATA_CONST.__objc_selrefs: 0xe728
+  __DATA_CONST.__objc_protorefs: 0x1e8
   __DATA_CONST.__objc_superrefs: 0x840
-  __DATA_CONST.__objc_arraydata: 0x278
-  __DATA_CONST.__got: 0x38a0
-  __AUTH_CONST.__const: 0x962d8
-  __AUTH_CONST.__cfstring: 0x1a9e0
-  __AUTH_CONST.__objc_const: 0x2c670
+  __DATA_CONST.__objc_arraydata: 0x270
+  __DATA_CONST.__got: 0x38f8
+  __AUTH_CONST.__const: 0x99740
+  __AUTH_CONST.__cfstring: 0x1ab80
+  __AUTH_CONST.__objc_const: 0x2cd10
   __AUTH_CONST.__weak_auth_got: 0x20
-  __AUTH_CONST.__objc_intobj: 0xd08
-  __AUTH_CONST.__objc_arrayobj: 0x288
+  __AUTH_CONST.__objc_intobj: 0xcf0
   __AUTH_CONST.__objc_dictobj: 0x28
+  __AUTH_CONST.__objc_arrayobj: 0x270
   __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH_CONST.__objc_floatobj: 0x20
-  __AUTH_CONST.__auth_got: 0x3778
-  __AUTH.__objc_data: 0x6818
-  __AUTH.__data: 0xa9b8
-  __DATA.__objc_ivar: 0x167c
-  __DATA.__data: 0xd384
+  __AUTH_CONST.__auth_got: 0x3830
+  __AUTH.__objc_data: 0x6b80
+  __AUTH.__data: 0xab48
+  __DATA.__objc_ivar: 0x16b8
+  __DATA.__data: 0xd6f4
   __DATA.__crash_info: 0x148
-  __DATA.__bss: 0x46528
-  __DATA.__common: 0xe6c
+  __DATA.__bss: 0x46cc8
+  __DATA.__common: 0xe5c
   __DATA_DIRTY.__objc_data: 0x25d0
   __DATA_DIRTY.__data: 0x10
   __DATA_DIRTY.__bss: 0x888

   - /usr/lib/swift/libswift_DarwinFoundation2.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 45385
-  Symbols:   29239
-  CStrings:  8016
+  Functions: 46086
+  Symbols:   29508
+  CStrings:  8078
 
Symbols:
+ +[MFExchangeAccount mailboxesNeedRelaunchForGraph:]
+ +[MFExchangeAccount relaunchToStartGraphMigration]
+ +[MFExchangeMessage libraryMessagesForItemIDs:inMailbox:options:includingMigratedRemoteIDs:]
+ +[MFMessageChangeManager_macOS _shownOversizedDraftErrorKeys]
+ +[MFMessageChangeManager_macOS isOversizedDraftSyncError:mailboxType:]
+ +[MFMessageChangeManager_macOS shouldDisplayOversizedDraftErrorWithKey:]
+ +[MFMessageChangeManager_macOS test_resetShownOversizedDraftErrors]
+ -[MFEWSFetchMessageMetadataOperation _itemIDsByTypeNeedingFetchForBatch:]
+ -[MFEWSFetchMessageMetadataOperation knownMessagesMailboxURL]
+ -[MFEWSFetchMessageMetadataOperation listedChangeKeysByItemID]
+ -[MFEWSFetchMessageMetadataOperation setKnownMessagesMailboxURL:]
+ -[MFEWSFetchMessageMetadataOperation setListedChangeKeysByItemID:]
+ -[MFEWSMailboxItemsBatch deltaChangeKeysByItemID]
+ -[MFEWSMailboxItemsBatch deltaFlagsByItemID]
+ -[MFEWSMailboxItemsBatch deltaFlagsOnlyItemIDs]
+ -[MFEWSMailboxItemsBatch setDeltaChangeKeysByItemID:]
+ -[MFEWSMailboxItemsBatch setDeltaFlagsByItemID:]
+ -[MFEWSMailboxItemsBatch setDeltaFlagsOnlyItemIDs:]
+ -[MFEWSMailboxSyncTask _describeSyncState:]
+ -[MFEWSMailboxSyncTask _unsavedBatchCount]
+ -[MFEWSMailboxSyncTask canStartFlagListing]
+ -[MFEWSMailboxSyncTask canStartFlagPersist]
+ -[MFEWSMailboxSyncTask canStartReconcile]
+ -[MFEWSMailboxSyncTask fetchFlagsOperation]
+ -[MFEWSMailboxSyncTask fetchMessageFlagsOperation:didFetchFlagsByItemID:changeKeysByItemID:]
+ -[MFEWSMailboxSyncTask flagsToPersist]
+ -[MFEWSMailboxSyncTask isListingFlags]
+ -[MFEWSMailboxSyncTask isPendingGraphMigrationResync]
+ -[MFEWSMailboxSyncTask listedChangeKeys]
+ -[MFEWSMailboxSyncTask needsFlagListing]
+ -[MFEWSMailboxSyncTask persistFlagsOperation]
+ -[MFEWSMailboxSyncTask setFetchFlagsOperation:]
+ -[MFEWSMailboxSyncTask setFlagsToPersist:]
+ -[MFEWSMailboxSyncTask setListedChangeKeys:]
+ -[MFEWSMailboxSyncTask setNeedsFlagListing:]
+ -[MFEWSMailboxSyncTask setPersistFlagsOperation:]
+ -[MFEWSStore _setServerFlagsByMessages:hookResponder:generationWindow:]
+ -[MFEWSStore updateServerFlagsByMessages:]
+ -[MFExchangeAccount _markNeedsRelaunchForGraph]
+ -[MFExchangeAccount _migrationFailedError]
+ -[MFExchangeAccount _offerRelaunchToStartGraphMigration]
+ -[MFExchangeAccount _updateGraphMigrationRequestTimings]
+ -[MFExchangeAccount forgetGraphMigrationFlagListingForMailbox:]
+ -[MFExchangeAccount graphMigrationFlagsWereListedForMailbox:changeKeysByItemID:]
+ -[MFExchangeAccount graphMigrationRequestTimings]
+ -[MFExchangeAccount hasListedGraphMigrationFlagsForMailbox:]
+ -[MFExchangeAccount listedGraphMigrationChangeKeysForMailbox:]
+ -[MFExchangeAccount needsRelaunchForGraph]
+ -[MFExchangeAccount setGraphMigrationRequestTimings:]
+ -[MFExchangeAccount setNeedsRelaunchForGraph:]
+ -[MFExchangeAccount setUserOofSettingsState:internalReply:externalReply:startTime:endTime:externalAudience:]
+ -[MFExchangeAccount webPushLocalFolderIDForItemID:]
+ -[MFLibrary mailboxIDForRemoteIDs:inRemoteMailboxes:]
+ GCC_except_table208
+ GCC_except_table254
+ GCC_except_table255
+ GCC_except_table264
+ GCC_except_table334
+ GCC_except_table358
+ GCC_except_table359
+ GCC_except_table362
+ GCC_except_table365
+ GCC_except_table366
+ GCC_except_table369
+ GCC_except_table377
+ GCC_except_table378
+ GCC_except_table384
+ GCC_except_table385
+ GCC_except_table390
+ GCC_except_table391
+ GCC_except_table394
+ GCC_except_table395
+ GCC_except_table402
+ GCC_except_table403
+ GCC_except_table413
+ GCC_except_table416
+ GCC_except_table417
+ GCC_except_table421
+ GCC_except_table422
+ GCC_except_table458
+ GCC_except_table463
+ GCC_except_table471
+ GCC_except_table472
+ GCC_except_table484
+ GCC_except_table485
+ GCC_except_table505
+ GCC_except_table513
+ GCC_except_table519
+ GCC_except_table527
+ GCC_except_table528
+ GCC_except_table533
+ GCC_except_table536
+ _MFExchangeAccountNeedsRelaunchForGraphNotification
+ _MFExchangeErrorClassify
+ _MFExchangeItemIDForRemoteID
+ _MFGraphDeltaMessageFlagsMask
+ _MFGraphExtendedPropertyMessageFlagsMask
+ _OBJC_CLASS_$_MFEWSMessageFlagsOperations
+ _OBJC_CLASS_$_MFGraphRequestTimings
+ _OBJC_CLASS_$_MFItemParentFolderResponse
+ _OBJC_CLASS_$_MFListMessageFlagsResponse
+ _OBJC_CLASS_$__TtC4MailP33_3C1E3E50A35C243F6FB83ADDB901BD6126FetchMessageFlagsOperation
+ _OBJC_CLASS_$__TtC4MailP33_3C1E3E50A35C243F6FB83ADDB901BD6128PersistMessageFlagsOperation
+ _OBJC_IVAR_$_MFEWSFetchMessageMetadataOperation._knownMessagesMailboxURL
+ _OBJC_IVAR_$_MFEWSFetchMessageMetadataOperation._listedChangeKeysByItemID
+ _OBJC_IVAR_$_MFEWSMailboxItemsBatch._deltaChangeKeysByItemID
+ _OBJC_IVAR_$_MFEWSMailboxItemsBatch._deltaFlagsByItemID
+ _OBJC_IVAR_$_MFEWSMailboxItemsBatch._deltaFlagsOnlyItemIDs
+ _OBJC_IVAR_$_MFEWSMailboxSyncTask._batchesSaved
+ _OBJC_IVAR_$_MFEWSMailboxSyncTask._fetchFlagsOperation
+ _OBJC_IVAR_$_MFEWSMailboxSyncTask._flagsToPersist
+ _OBJC_IVAR_$_MFEWSMailboxSyncTask._lastSavedSyncState
+ _OBJC_IVAR_$_MFEWSMailboxSyncTask._listedChangeKeys
+ _OBJC_IVAR_$_MFEWSMailboxSyncTask._needsFlagListing
+ _OBJC_IVAR_$_MFEWSMailboxSyncTask._persistFlagsOperation
+ _OBJC_IVAR_$_MFExchangeAccount._graphMigrationRequestTimings
+ _OBJC_IVAR_$_MFExchangeAccount._listedChangeKeysByMailbox
+ _OBJC_IVAR_$_MFExchangeAccount._needsRelaunchForGraph
+ _OBJC_METACLASS_$_MFEWSMessageFlagsOperations
+ _OBJC_METACLASS_$_MFGraphRequestTimings
+ _OBJC_METACLASS_$_MFItemParentFolderResponse
+ _OBJC_METACLASS_$_MFListMessageFlagsResponse
+ _OBJC_METACLASS_$__TtC4MailP33_3C1E3E50A35C243F6FB83ADDB901BD6126FetchMessageFlagsOperation
+ _OBJC_METACLASS_$__TtC4MailP33_3C1E3E50A35C243F6FB83ADDB901BD6128PersistMessageFlagsOperation
+ __CLASS_METHODS_MFEWSMessageFlagsOperations
+ __DATA_MFEWSMessageFlagsOperations
+ __DATA_MFGraphRequestTimings
+ __DATA_MFItemParentFolderResponse
+ __DATA_MFListMessageFlagsResponse
+ __DATA__TtC4MailP33_3C1E3E50A35C243F6FB83ADDB901BD6126FetchMessageFlagsOperation
+ __DATA__TtC4MailP33_3C1E3E50A35C243F6FB83ADDB901BD6128PersistMessageFlagsOperation
+ __INSTANCE_METHODS_MFEWSMessageFlagsOperations
+ __INSTANCE_METHODS_MFGraphRequestTimings
+ __INSTANCE_METHODS_MFItemParentFolderResponse
+ __INSTANCE_METHODS_MFListMessageFlagsResponse
+ __INSTANCE_METHODS__TtC4MailP33_3C1E3E50A35C243F6FB83ADDB901BD6126FetchMessageFlagsOperation
+ __INSTANCE_METHODS__TtC4MailP33_3C1E3E50A35C243F6FB83ADDB901BD6128PersistMessageFlagsOperation
+ __IVARS_MFGraphRequestTimings
+ __IVARS_MFItemParentFolderResponse
+ __IVARS_MFListMessageFlagsResponse
+ __IVARS__TtC4MailP33_3C1E3E50A35C243F6FB83ADDB901BD6126FetchMessageFlagsOperation
+ __IVARS__TtC4MailP33_3C1E3E50A35C243F6FB83ADDB901BD6128PersistMessageFlagsOperation
+ __METACLASS_DATA_MFEWSMessageFlagsOperations
+ __METACLASS_DATA_MFGraphRequestTimings
+ __METACLASS_DATA_MFItemParentFolderResponse
+ __METACLASS_DATA_MFListMessageFlagsResponse
+ __METACLASS_DATA__TtC4MailP33_3C1E3E50A35C243F6FB83ADDB901BD6126FetchMessageFlagsOperation
+ __METACLASS_DATA__TtC4MailP33_3C1E3E50A35C243F6FB83ADDB901BD6128PersistMessageFlagsOperation
+ __OBJC_$_CLASS_METHODS_MFMessageChangeManager_macOS
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_MFEWSFetchMessageFlagsOperationDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_MFEWSFetchMessageFlagsOperationDelegate
+ __OBJC_$_PROTOCOL_REFS_MFEWSFetchMessageFlagsOperationDelegate
+ __OBJC_LABEL_PROTOCOL_$_MFEWSFetchMessageFlagsOperationDelegate
+ __OBJC_PROTOCOL_$_MFEWSFetchMessageFlagsOperationDelegate
+ __PROPERTIES_MFItemParentFolderResponse
+ __PROPERTIES_MFListMessageFlagsResponse
+ ___47-[MFExchangeAccount _markNeedsRelaunchForGraph]_block_invoke
+ ___51+[MFExchangeAccount mailboxesNeedRelaunchForGraph:]_block_invoke
+ ___51+[MFExchangeAccount mailboxesNeedRelaunchForGraph:]_block_invoke_2
+ ___51-[MFExchangeAccount webPushLocalFolderIDForItemID:]_block_invoke
+ ___53-[MFLibrary mailboxIDForRemoteIDs:inRemoteMailboxes:]_block_invoke
+ ___56-[MFExchangeAccount _offerRelaunchToStartGraphMigration]_block_invoke
+ ___61+[MFMessageChangeManager_macOS _shownOversizedDraftErrorKeys]_block_invoke
+ ___71-[MFEWSStore _setServerFlagsByMessages:hookResponder:generationWindow:]_block_invoke
+ ___73-[MFEWSFetchMessageMetadataOperation _itemIDsByTypeNeedingFetchForBatch:]_block_invoke
+ ___73-[MFEWSFetchMessageMetadataOperation _itemIDsByTypeNeedingFetchForBatch:]_block_invoke_2
+ ___92-[MFEWSMailboxSyncTask fetchMessageFlagsOperation:didFetchFlagsByItemID:changeKeysByItemID:]_block_invoke
+ ___block_descriptor_32_e19_B16?0"MFMailbox"8l
+ ___block_descriptor_40_ea8_32s_e35_B24?0"NSString"8"NSDictionary"16l
+ ___block_descriptor_64_ea8_32s40s48s56r_e35_v32?0"NSString"8"NSNumber"16^B24l
+ __offerRelaunchToStartGraphMigration.onceToken
+ __shownOversizedDraftErrorKeys.onceToken
+ _associated conformance 4Mail26ExchangeWebPushCoordinatorC11SyncTrigger33_2DEFA6732264CFB6B1C269051799BDD1LLOSHAASQ
+ _associated conformance 4Mail26ExchangeWebPushCoordinatorC14SyncWindowKind33_2DEFA6732264CFB6B1C269051799BDD1LLOSHAASQ
+ _associated conformance 4Mail26ExchangeWebPushCoordinatorC14SyncWindowKind33_2DEFA6732264CFB6B1C269051799BDD1LLOs12CaseIterableAA8AllCasessAGP_Sl
+ _associated conformance 4Mail34ExchangeWebPushNotificationPayloadO10ChangeTypeOSHAASQ
+ _flat unique So39MFEWSFetchMessageFlagsOperationDelegate_p
+ _get_enum_tag_for_layout_string 4Mail26ExchangeWebPushCoordinatorC10Resolution33_2DEFA6732264CFB6B1C269051799BDD1LLO
+ _get_enum_tag_for_layout_string 4Mail26ExchangeWebPushSyncRequestOSg
+ _get_enum_tag_for_layout_string 4Mail31ExchangeWebPushCoalescingWindowV7ClosingO
+ _get_enum_tag_for_layout_string Ieg_Sg
+ _objc_msgSend$ExternalAudience
+ _objc_msgSend$_describeSyncState:
+ _objc_msgSend$_itemIDsByTypeNeedingFetchForBatch:
+ _objc_msgSend$_markNeedsRelaunchForGraph
+ _objc_msgSend$_migrationFailedError
+ _objc_msgSend$_offerRelaunchToStartGraphMigration
+ _objc_msgSend$_setServerFlagsByMessages:hookResponder:generationWindow:
+ _objc_msgSend$_shownOversizedDraftErrorKeys
+ _objc_msgSend$_unsavedBatchCount
+ _objc_msgSend$_updateGraphMigrationRequestTimings
+ _objc_msgSend$canStartFlagListing
+ _objc_msgSend$canStartFlagPersist
+ _objc_msgSend$canStartReconcile
+ _objc_msgSend$changeKeysByItemID
+ _objc_msgSend$deltaChangeKeysByItemID
+ _objc_msgSend$deltaFlagsByItemID
+ _objc_msgSend$deltaFlagsOnlyItemIDs
+ _objc_msgSend$expandedUnifiedMailboxes
+ _objc_msgSend$fetchFlagsOperation
+ _objc_msgSend$fetchMessageFlagsOperation:didFetchFlagsByItemID:changeKeysByItemID:
+ _objc_msgSend$fetchOperationWithFolderIDString:delegate:
+ _objc_msgSend$flagsByItemID
+ _objc_msgSend$flagsToPersist
+ _objc_msgSend$forgetGraphMigrationFlagListingForMailbox:
+ _objc_msgSend$getItemParentFolderWithItemID:
+ _objc_msgSend$graphMigrationFlagsWereListedForMailbox:changeKeysByItemID:
+ _objc_msgSend$graphMigrationRequestTimings
+ _objc_msgSend$hasListedGraphMigrationFlagsForMailbox:
+ _objc_msgSend$initWithAccount:isStarted:
+ _objc_msgSend$initWithFlagsByItemID:changeKeysByItemID:nextLink:
+ _objc_msgSend$isListingFlags
+ _objc_msgSend$isOversizedDraftSyncError:mailboxType:
+ _objc_msgSend$isPendingGraphMigrationResync
+ _objc_msgSend$knownMessagesMailboxURL
+ _objc_msgSend$libraryMessagesForItemIDs:inMailbox:options:includingMigratedRemoteIDs:
+ _objc_msgSend$listMessageFlagsWithFolderID:nextLink:
+ _objc_msgSend$listedChangeKeys
+ _objc_msgSend$listedChangeKeysByItemID
+ _objc_msgSend$listedGraphMigrationChangeKeysForMailbox:
+ _objc_msgSend$logWithAccountName:
+ _objc_msgSend$mailboxIDForRemoteIDs:inRemoteMailboxes:
+ _objc_msgSend$needsFlagListing
+ _objc_msgSend$needsRelaunchForGraph
+ _objc_msgSend$nextLink
+ _objc_msgSend$persistFlagsOperation
+ _objc_msgSend$persistOperationWithMailboxURL:flagsByItemID:
+ _objc_msgSend$predicateWithBlock:
+ _objc_msgSend$relaunchToStartGraphMigration
+ _objc_msgSend$setDeltaChangeKeysByItemID:
+ _objc_msgSend$setDeltaFlagsByItemID:
+ _objc_msgSend$setDeltaFlagsOnlyItemIDs:
+ _objc_msgSend$setFetchFlagsOperation:
+ _objc_msgSend$setFlagsToPersist:
+ _objc_msgSend$setGraphMigrationRequestTimings:
+ _objc_msgSend$setKnownMessagesMailboxURL:
+ _objc_msgSend$setListedChangeKeys:
+ _objc_msgSend$setListedChangeKeysByItemID:
+ _objc_msgSend$setNeedsFlagListing:
+ _objc_msgSend$setNeedsRelaunchForGraph:
+ _objc_msgSend$setPersistFlagsOperation:
+ _objc_msgSend$shouldDisplayOversizedDraftErrorWithKey:
+ _objc_msgSend$strongToStrongObjectsMapTable
+ _objc_msgSend$updateServerFlagsByMessages:
+ _objc_msgSend$webPushLocalFolderIDForItemID:
+ _sShownOversizedDraftErrorKeys
+ _symbolic $s4Mail18TimingItemCounting33_358C2A1F6007F72385C5D1B579DB72AELLP
+ _symbolic SDySS_____G 4Mail18GraphRequestTotals33_0C1C985543023A2E6EA9F9BCBF925422LLV
+ _symbolic SDySS_____G 4Mail26ExchangeWebPushCoordinatorC10Resolution33_2DEFA6732264CFB6B1C269051799BDD1LLO
+ _symbolic SDySS_____G______Sgt 4Mail18GraphRequestTotals33_0C1C985543023A2E6EA9F9BCBF925422LLV s15ContinuousClockV7InstantV
+ _symbolic SDySo16MFLibraryMessageCSDySSSo8NSNumberCGG
+ _symbolic SDy__________G 4Mail26ExchangeWebPushCoordinatorC14SyncWindowKind33_2DEFA6732264CFB6B1C269051799BDD1LLO AC0fG5StateAELLV
+ _symbolic SS6itemID_So16MFLibraryMessageC7messaget
+ _symbolic SS6itemID_t
+ _symbolic SS8folderID_SSSg8nextLinkt
+ _symbolic SS______t 4Mail18GraphRequestTotals33_0C1C985543023A2E6EA9F9BCBF925422LLV
+ _symbolic SS______t 4Mail26ExchangeWebPushCoordinatorC10Resolution33_2DEFA6732264CFB6B1C269051799BDD1LLO
+ _symbolic SaySS3key______5valuetG 4Mail18GraphRequestTotals33_0C1C985543023A2E6EA9F9BCBF925422LLV
+ _symbolic SaySS6itemID_So16MFLibraryMessageC7messagetG
+ _symbolic Say_____G 4Mail26ExchangeWebPushCoordinatorC14SyncWindowKind33_2DEFA6732264CFB6B1C269051799BDD1LLO
+ _symbolic Say_____G 4Mail34ExchangeWebPushNotificationPayloadO5EntryV
+ _symbolic ShySSG______t 4Mail34ExchangeWebPushNotificationPayloadO16ChangeTypeCountsV
+ _symbolic So16MFLibraryMessageC_SDySSSo8NSNumberCGt
+ _symbolic So21MFGraphRequestTimingsCXDXMT
+ _symbolic So25MFEWSNetworkTaskOperationC
+ _symbolic So29MFEWSPersistenceTaskOperationC
+ _symbolic _____ 4Mail18GraphRequestTotals33_0C1C985543023A2E6EA9F9BCBF925422LLV
+ _symbolic _____ 4Mail24GraphRequestTimingsState33_0C1C985543023A2E6EA9F9BCBF925422LLV
+ _symbolic _____ 4Mail26ExchangeWebPushCoordinatorC10Resolution33_2DEFA6732264CFB6B1C269051799BDD1LLO
+ _symbolic _____ 4Mail26ExchangeWebPushCoordinatorC11SyncTrigger33_2DEFA6732264CFB6B1C269051799BDD1LLO
+ _symbolic _____ 4Mail26ExchangeWebPushCoordinatorC14SyncWindowKind33_2DEFA6732264CFB6B1C269051799BDD1LLO
+ _symbolic _____ 4Mail26ExchangeWebPushCoordinatorC15SyncWindowState33_2DEFA6732264CFB6B1C269051799BDD1LLV
+ _symbolic _____ 4Mail26ExchangeWebPushSyncRequestO
+ _symbolic _____ 4Mail26FetchMessageFlagsOperation33_3C1E3E50A35C243F6FB83ADDB901BD61LLC
+ _symbolic _____ 4Mail28PersistMessageFlagsOperation33_3C1E3E50A35C243F6FB83ADDB901BD61LLC
+ _symbolic _____ 4Mail31ExchangeWebPushCoalescingWindowV
+ _symbolic _____ 4Mail31ExchangeWebPushCoalescingWindowV7ClosingO
+ _symbolic _____ 4Mail31ExchangeWebPushCoalescingWindowV9AdmissionO
+ _symbolic _____ 4Mail34ExchangeWebPushNotificationPayloadO10ChangeTypeO
+ _symbolic _____ 4Mail34ExchangeWebPushNotificationPayloadO16ChangeTypeCountsV
+ _symbolic _____ 4Mail34ExchangeWebPushNotificationPayloadO5EntryV
+ _symbolic _____ s8DurationV
+ _symbolic _____10generation_t s6UInt64V
+ _symbolic _____Sg 4Mail26ExchangeWebPushSyncRequestO
+ _symbolic _____Sg 4Mail34ExchangeWebPushNotificationPayloadO10ChangeTypeO
+ _symbolic _____Sg 9GraphSync0aB19MessageListResourceV
+ _symbolic _____Sg 9GraphSync0aB24PreferredBodyContentTypeO
+ _symbolic _____Sg_ABt 9GraphSync0aB18ImportanceResourceO
+ _symbolic _____Sg_ABt s15ContinuousClockV7InstantV
+ _symbolic ______Si6merged_____11changeTypes_____10generationt 4Mail26ExchangeWebPushSyncRequestO AA0bcD19NotificationPayloadO16ChangeTypeCountsV s6UInt64V
+ _symbolic ___________t 4Mail26ExchangeWebPushCoordinatorC14SyncWindowKind33_2DEFA6732264CFB6B1C269051799BDD1LLO AC0fG5StateAELLV
+ _symbolic ______p 4Mail18TimingItemCounting33_358C2A1F6007F72385C5D1B579DB72AELLP
+ _symbolic ______pSgXw So39MFEWSFetchMessageFlagsOperationDelegateP
+ _symbolic _____ySSSo8NSNumberC_G SD4KeysV
+ _symbolic _____ySS______G SD6ValuesV 4Mail18GraphRequestTotals33_0C1C985543023A2E6EA9F9BCBF925422LLV
+ _symbolic _____ySaySS3key______5valuetGG s16IndexingIteratorV 4Mail18GraphRequestTotals33_0C1C985543023A2E6EA9F9BCBF925422LLV
+ _symbolic _____ySaySS6itemID_So16MFLibraryMessageC7messagetGG s16IndexingIteratorV
+ _symbolic _____ySaySo16MFLibraryMessageCGG s16IndexingIteratorV
+ _symbolic _____ySay_____GG s16IndexingIteratorV 4Mail26ExchangeWebPushCoordinatorC14SyncWindowKind33_2DEFA6732264CFB6B1C269051799BDD1LLO
+ _symbolic _____ySay_____GG s16IndexingIteratorV 4Mail34ExchangeWebPushNotificationPayloadO5EntryV
+ _symbolic _____ySiG s16StrideToIteratorV
+ _symbolic _____ySiG s8StrideToV
+ _symbolic _____ySo8NSNumberCSaySSG_G SD6ValuesV
+ _symbolic yycSd_yyYbctc
+ _symbolic yycSg
+ _type_layout_string 4Mail18GraphRequestTotals33_0C1C985543023A2E6EA9F9BCBF925422LLV
+ _type_layout_string 4Mail26ExchangeWebPushCoordinatorC10Resolution33_2DEFA6732264CFB6B1C269051799BDD1LLO
+ _type_layout_string 4Mail26ExchangeWebPushCoordinatorC15SyncWindowState33_2DEFA6732264CFB6B1C269051799BDD1LLV
+ _type_layout_string 4Mail26ExchangeWebPushSyncRequestO
+ _type_layout_string 4Mail31ExchangeWebPushCoalescingWindowV
+ _type_layout_string 4Mail31ExchangeWebPushCoalescingWindowV7ClosingO
+ _type_layout_string 4Mail34ExchangeWebPushNotificationPayloadO16ChangeTypeCountsV
+ _type_layout_string 4Mail34ExchangeWebPushNotificationPayloadO5EntryV
- -[MFExchangeAccount _relaunchMailAfterFlipToGraph]
- -[MFExchangeAccount setUserOofSettingsState:internalReply:externalReply:startTime:endTime:]
- -[MFExchangeAccount webPushSubscribableFolderIDs]
- GCC_except_table256
- GCC_except_table257
- GCC_except_table313
- GCC_except_table360
- GCC_except_table363
- GCC_except_table364
- GCC_except_table367
- GCC_except_table368
- GCC_except_table371
- GCC_except_table375
- GCC_except_table379
- GCC_except_table380
- GCC_except_table386
- GCC_except_table387
- GCC_except_table392
- GCC_except_table393
- GCC_except_table397
- GCC_except_table398
- GCC_except_table406
- GCC_except_table407
- GCC_except_table415
- GCC_except_table419
- GCC_except_table420
- GCC_except_table427
- GCC_except_table428
- GCC_except_table460
- GCC_except_table465
- GCC_except_table481
- GCC_except_table482
- GCC_except_table503
- GCC_except_table511
- GCC_except_table517
- GCC_except_table523
- GCC_except_table524
- GCC_except_table529
- GCC_except_table532
- ___50-[MFExchangeAccount _relaunchMailAfterFlipToGraph]_block_invoke
- __relaunchMailAfterFlipToGraph.onceToken
- _objc_msgSend$AllowExternalOof
- _objc_msgSend$_relaunchMailAfterFlipToGraph
- _objc_msgSend$webPushSubscribableFolderIDs
CStrings:
+ " deleted="
+ " matched="
+ " other="
+ " resolved="
+ " updated="
+ "%@(hash: %lu)"
+ "%{public}@ Fetching %lu items that changed since the flag listing"
+ "%{public}@ Listed flags for %lu items"
+ "%{public}@ Listing message flags failed, fetching every item: %{public}@"
+ "%{public}@ Requesting delta page from %{public}@, saved sync state is %{public}@, unsaved batches: %lu (to fetch %lu, fetching %lu, to persist %lu)"
+ "%{public}@ Saved sync state %{public}@ (was %{public}@), batches saved by this task: %lu, unsaved batches left: %lu%{public}@"
+ "%{public}@ Server rejected sync state %{public}@, saved sync state is %{public}@, unsaved batches: %lu"
+ "%{public}@ Skipping metadata for %lu known items"
+ "%{public}@ Sync ended: last saved sync state %{public}@, batches saved by this task: %lu, unsaved batches: %lu"
+ "%{public}@ Tried to sync with an invalid sync state (hash: %lu): http status %{public}@, server code %{public}@. Starting fresh synchronization."
+ "%{public}s Listed flags for %{public}ld items, changing %{public}ld"
+ "+[MFMessageChangeManager_macOS test_resetShownOversizedDraftErrors]"
+ ", caught up"
+ "-[MFLibrary mailboxIDForRemoteIDs:inRemoteMailboxes:]"
+ "/^sdk/System/Library/PrivateFrameworks/EmailCore.framework/Headers/ECFlagChangeMessageActionResults.h"
+ "/^sdk/System/Library/PrivateFrameworks/EmailCore.framework/Headers/ECTransferMessageAction.h"
+ "/^sdk/System/Library/PrivateFrameworks/EmailCore.framework/Headers/ECTransferMessageActionResults.h"
+ "/me/messages"
+ "Alert title shown when a draft is too large to save to the account."
+ "B16@?0@\"MFMailbox\"8"
+ "B24@?0@\"NSString\"8@\"NSDictionary\"16"
+ "Could not build a message from the Graph resource for %{private}s, treating it as missing"
+ "Draft Sync: refusing oversized create: %{public}ld bytes, limit %{public}ld, s/mime: %{bool,public}d"
+ "DraftNotSavedToAccount"
+ "DraftTooLargeForProviderMessageFormat%1$@"
+ "EWSGraphMigrationErrorDescription"
+ "EWSGraphMigrationErrorRecoverySuggestion"
+ "ErrorMessageSizeExceeded"
+ "Format for alert shown when a message can't be delivered because its size exceeds the maximum an Exchange server allows."
+ "Gateway request refused: %{public}@ with error: %{public}@"
+ "Initial Migration sync work account=%{public}s elapsed=%{public}.*fs requestTime=%{public}.*fs requests=%{public}ld"
+ "Initial Migration sync work account=%{public}s type=%{public}s count=%{public}ld failures=%{public}ld items=%{public}ld total=%{public}.*fs avg=%{public}.*fms max=%{public}.*fms"
+ "Integer 0x0E17"
+ "Long 0x0E08"
+ "MFExchangeAccountNeedsRelaunchForGraphNotification"
+ "Mail.FetchMessageFlagsOperation"
+ "Mail.MFItemParentFolderResponse"
+ "Mail.MFListMessageFlagsResponse"
+ "Mail.PersistMessageFlagsOperation"
+ "Mail/MFEWSMessageFlagsOperations.swift"
+ "Relaunching Mail to start the EWS to Graph migration"
+ "Response for getItemParentFolder: expected GraphSyncMessageResource, got %s"
+ "Response for listMessageFlags: expected GraphSyncMessageListResource, got %s"
+ "SELECT remote_mailbox FROM messages WHERE remote_mailbox IN (SELECT ROWID FROM mailboxes WHERE url IN %@) AND remote_id IN %@ LIMIT 1"
+ "The GraphSyncGetMessageRequest failed, stopping the remaining items: %@"
+ "The GraphSyncGetMessageRequest was rejected for one message, treating it as missing: %@"
+ "changeType"
+ "created"
+ "created="
+ "deltaLink"
+ "empty"
+ "finding mailbox for remote ID"
+ "folderID nextLink "
+ "folders"
+ "followUp"
+ "graphExchangeSync"
+ "id eq '"
+ "immediate"
+ "invalidated"
+ "me/messages"
+ "missed"
+ "nextLink"
+ "parentFolderId"
+ "serverDidReportUnavailable"
+ "singleValueExtendedProperties($filter="
+ "updated"
+ "webpush account released; tearing down push state account=%{private,mask.hash}s"
+ "webpush coverage transition covered=%{public}s folders=%{public}ld account=%{private,mask.hash}s"
+ "webpush keystore discarding keys of a deleted account=%{private,mask.hash}s"
+ "webpush stage=0 flag enabled=%{public}s previous=%{public}s account=%{private,mask.hash}s"
+ "webpush stage=1 eligibility eligible=no reason=%{public}s account=%{private,mask.hash}s"
+ "webpush stage=10 sync scope=nothing"
+ "webpush stage=10 sync trigger=%{public}s scope=account %{public}s account=%{private,mask.hash}s"
+ "webpush stage=10 sync trigger=%{public}s scope=folders count=%{public}ld %{public}s account=%{private,mask.hash}s"
+ "webpush stage=10a coalesced scope=%{public}s count=%{public}ld account=%{private,mask.hash}s"
+ "webpush stage=10c coalescing closed scope=%{public}s merged=%{public}ld followUp=yes account=%{private,mask.hash}s"
+ "webpush stage=10c coalescing closed scope=%{public}s merged=0 followUp=no account=%{private,mask.hash}s"
+ "webpush stage=10c coalescing dropped scope=%{public}s reason=%{public}s merged=%{public}ld account=%{private,mask.hash}s"
+ "webpush stage=2 coverage covered=%{public}ld needsRenewal=%{public}ld expired=%{public}ld stalePending=%{public}ld backingOff=%{public}ld orphaned=%{public}ld unverified=%{public}ld needsSubscribe=%{public}ld account=%{private,mask.hash}s"
+ "webpush stage=6 graphCreate resource=%{public}s topic=%{private}s"
+ "webpush stage=7 graphCreate failed resource=%{public}s error=%{public}s code=%{public}ld serverCode=%{public}s backoff=%{public}ldmin"
+ "webpush stage=9c resolve created itemID via Graph failed error=%{public}s code=%{public}ld"
+ "\xa1"
- " matchedLocal="
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/Library/PrivateFrameworks/EmailCore.framework/Headers/ECFlagChangeMessageActionResults.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/Library/PrivateFrameworks/EmailCore.framework/Headers/ECTransferMessageAction.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/Library/PrivateFrameworks/EmailCore.framework/Headers/ECTransferMessageActionResults.h"
- "/me/mailFolders/"
- "/me/mailFolders/{id}/messages"
- "/messages"
- "GraphSync"
- "GraphSyncErrorMessage"
- "The GraphSyncGetMessageRequest threw an exception, error: %@"
- "The GraphSyncGetMessageRequest was throttled, stopping the remaining items: %@"
- "graphMigration"
- "singleValueExtendedProperties($filter=id eq 'Long 0x0E08' or id eq 'Integer 0x0E17' or id eq 'Integer 0x1095' or id eq 'Integer 0x1081' or id eq 'Boolean {A7B529B5-4B75-47A7-A24F-20743D6C55CD} Name MessageJunkFlag' or id eq 'Boolean {A7B529B5-4B75-47A7-A24F-20743D6C55CD} Name MessageNotJunkFlag' or id eq 'Boolean {A7B529B5-4B75-47A7-A24F-20743D6C55CD} Name MessageJunkRecordedFlag' or id eq 'Boolean {A7B529B5-4B75-47A7-A24F-20743D6C55CD} Name MessageRedirectedFlag')"
- "singleValueExtendedProperties($filter=id eq 'Long 0x0E08' or id eq 'String 0x1039' or id eq 'Integer 0x0E17' or id eq 'Integer 0x1095' or id eq 'Integer 0x1081' or id eq 'Boolean {A7B529B5-4B75-47A7-A24F-20743D6C55CD} Name MessageJunkFlag' or id eq 'Boolean {A7B529B5-4B75-47A7-A24F-20743D6C55CD} Name MessageNotJunkFlag' or id eq 'Boolean {A7B529B5-4B75-47A7-A24F-20743D6C55CD} Name MessageJunkRecordedFlag' or id eq 'Boolean {A7B529B5-4B75-47A7-A24F-20743D6C55CD} Name MessageRedirectedFlag')"
- "webpush account released; tearing down push state account=%{private}s"
- "webpush coverage transition covered=%{public}s folders=%{public}ld account=%{private}s"
- "webpush keystore discarding keys of a deleted account=%{private}s"
- "webpush stage=0 flag enabled=%{public}s previous=%{public}s account=%{private}s"
- "webpush stage=1 eligibility eligible=no reason=%{public}s account=%{private}s"
- "webpush stage=10 sync scope=everything"
- "webpush stage=10 sync scope=folders count=%{public}ld"
- "webpush stage=10 sync scope=nothing (named only subscriptions we no longer track)"
- "webpush stage=2 coverage covered=%{public}ld needsRenewal=%{public}ld expired=%{public}ld stalePending=%{public}ld backingOff=%{public}ld orphaned=%{public}ld unverified=%{public}ld needsSubscribe=%{public}ld account=%{private}s"
- "webpush stage=6 graphCreate resourceShape=%{public}s topic=%{private}s"
- "webpush stage=7 graphCreate failed resourceShape=%{public}s error=%{public}s code=%{public}ld serverCode=%{public}s backoff=%{public}ldmin"
- "\x81"
```
