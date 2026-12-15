## ExchangeSync

> `/System/Library/PrivateFrameworks/ExchangeSync.framework/Versions/A/ExchangeSync`

```diff

-2080.300.51.0.0
-  __TEXT.__text: 0x25df48
-  __TEXT.__objc_methlist: 0x8a14
-  __TEXT.__const: 0xbb78
-  __TEXT.__gcc_except_tab: 0x1a98
-  __TEXT.__cstring: 0x107bb
-  __TEXT.__oslogstring: 0x19cfa
-  __TEXT.__swift5_typeref: 0x3a26
-  __TEXT.__swift5_reflstr: 0x3fc4
-  __TEXT.__swift5_assocty: 0xa58
-  __TEXT.__constg_swiftt: 0x3db8
-  __TEXT.__swift5_fieldmd: 0x4358
-  __TEXT.__swift5_proto: 0x5dc
-  __TEXT.__swift5_types: 0x528
+2080.400.21.0.0
+  __TEXT.__text: 0x278618
+  __TEXT.__objc_methlist: 0x8bec
+  __TEXT.__const: 0xc138
+  __TEXT.__gcc_except_tab: 0x1b2c
+  __TEXT.__cstring: 0x10ba3
+  __TEXT.__oslogstring: 0x1aee1
+  __TEXT.__swift5_typeref: 0x3d48
+  __TEXT.__swift5_reflstr: 0x4142
+  __TEXT.__swift5_assocty: 0xa70
+  __TEXT.__constg_swiftt: 0x3f48
+  __TEXT.__swift5_fieldmd: 0x454c
+  __TEXT.__swift5_proto: 0x5f8
+  __TEXT.__swift5_types: 0x560
   __TEXT.__swift5_protos: 0xd0
-  __TEXT.__swift5_capture: 0x11c8
-  __TEXT.__swift5_builtin: 0xdc
+  __TEXT.__swift5_capture: 0x1250
+  __TEXT.__swift5_builtin: 0x104
   __TEXT.__swift5_mpenum: 0x40
-  __TEXT.__unwind_info: 0x8468
-  __TEXT.__eh_frame: 0x6b2c
+  __TEXT.__unwind_info: 0x89a8
+  __TEXT.__eh_frame: 0x71a0
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x768
+  __DATA_CONST.__const: 0x7a0
   __DATA_CONST.__objc_classlist: 0x4f0
   __DATA_CONST.__objc_catlist: 0x20
   __DATA_CONST.__objc_protolist: 0xc0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x5248
+  __DATA_CONST.__objc_selrefs: 0x5390
   __DATA_CONST.__objc_protorefs: 0x38
   __DATA_CONST.__objc_superrefs: 0x250
-  __DATA_CONST.__objc_arraydata: 0x20
-  __DATA_CONST.__got: 0x1808
-  __AUTH_CONST.__const: 0xdcf0
-  __AUTH_CONST.__cfstring: 0x5f00
-  __AUTH_CONST.__objc_const: 0x13260
-  __AUTH_CONST.__objc_arrayobj: 0x18
-  __AUTH_CONST.__auth_got: 0x24a8
+  __DATA_CONST.__objc_arraydata: 0x38
+  __DATA_CONST.__got: 0x1840
+  __AUTH_CONST.__const: 0xe2e0
+  __AUTH_CONST.__cfstring: 0x6000
+  __AUTH_CONST.__objc_const: 0x133c0
+  __AUTH_CONST.__objc_arrayobj: 0x30
+  __AUTH_CONST.__auth_got: 0x2530
   __AUTH.__objc_data: 0x2b28
-  __AUTH.__data: 0x43f8
-  __DATA.__objc_ivar: 0xb48
-  __DATA.__data: 0x1e20
-  __DATA.__bss: 0xb140
-  __DATA.__common: 0x628
+  __AUTH.__data: 0x4490
+  __DATA.__objc_ivar: 0xb64
+  __DATA.__data: 0x1f38
+  __DATA.__bss: 0xb520
+  __DATA.__common: 0x620
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/ApplicationServices.framework/Versions/A/ApplicationServices

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 10184
-  Symbols:   9456
-  CStrings:  2552
+  Functions: 10525
+  Symbols:   9618
+  CStrings:  2614
 
Symbols:
+ +[EXSAccount liveACAccountWithIdentifier:error:]
+ +[EXSAccount serverReportedOwnerEmailAddressesForAccountKey:]
+ +[EXSAccount setLiveACAccountLookupForTesting:]
+ +[EXSAccount setServerReportedOwnerEmailAddresses:forAccountKey:]
+ +[EXSDataManager removeDatabaseFilesAtPath:log:]
+ +[EXSDataManager useWriteAheadLogOnConnection:log:]
+ +[EXSEWSGetDelegateFolderPermissionsOperation isDenialResponseCode:]
+ +[EXSEWSSyncUtils ianaTimeZoneNameForName:]
+ +[EXSEWSSyncUtils standardTimeZoneNameForTimeZoneDefinition:]
+ -[EXSAccount liveStateForDataclass:]
+ -[EXSAccountManager _saveParentACAccount:error:]
+ -[EXSAccountManager _updatePrincipalsOfParentWithIdentifier:mutation:]
+ -[EXSAccountManager removeDelegateFromAccountId:delegateSourceID:delegateKey:]
+ -[EXSCalendarItemProperties isOrganizerSpecified]
+ -[EXSCalendarItemProperties isOrganizer]
+ -[EXSCalendarItemProperties setIsOrganizer:]
+ -[EXSDataConsumerInstance _accountEnabledForDataClass:requiringConsumer:]
+ -[EXSDataConsumerInstance restartIfClientStoreMissingForAccount:]
+ -[EXSDataConsumerInstance restartedForMissingClientStore]
+ -[EXSDataConsumerInstance setRestartedForMissingClientStore:]
+ -[EXSDataManager(ChangeItems) hasUnpushedDeletionOfDistinguishedFolderType:itemType:pastWatermarkOfChangeSource:]
+ -[EXSSyncEngine _delegateAccountKeyForSourceIdentifier:ownerAccountID:]
+ -[EXSSyncEngine _removeDelegateIfStillTracked:]
+ -[EXSSyncEngine _scheduleRemovalOfDelegateDataSourceForAccountKey:]
+ -[EXSSyncEngine _trackedDelegatesToKeepAlongsideStartedAccounts:]
+ -[EXSSyncEngine removingDelegateKeys]
+ -[EXSSyncEngine setRemovingDelegateKeys:]
+ -[EXSSyncEngineInstance _applyDelegatePermission:]
+ -[EXSSyncEngineInstance checkClientStoresForUnchangedAccount]
+ -[EXSSyncEngineInstance syncProtocol:didResolveDelegatePermission:]
+ -[EXSSyncProtocol fireDelegatePermissionResolved:]
+ -[EXSSyncProtocol markCalendarOrganizerHydrationForGraphCutover]
+ GCC_except_table102
+ GCC_except_table104
+ GCC_except_table106
+ GCC_except_table108
+ GCC_except_table110
+ GCC_except_table112
+ GCC_except_table114
+ GCC_except_table116
+ GCC_except_table118
+ GCC_except_table120
+ GCC_except_table124
+ GCC_except_table128
+ GCC_except_table137
+ GCC_except_table64
+ GCC_except_table65
+ GCC_except_table67
+ GCC_except_table71
+ GCC_except_table72
+ GCC_except_table73
+ GCC_except_table77
+ GCC_except_table81
+ GCC_except_table92
+ GCC_except_table93
+ _EXSGlobalGraphFlagEnabled
+ _OBJC_CLASS_$_NSCharacterSet
+ _OBJC_IVAR_$_EXSCalendarItemProperties._isOrganizer
+ _OBJC_IVAR_$_EXSCalendarItemProperties._isOrganizerSpecified
+ _OBJC_IVAR_$_EXSDataConsumerInstance._drainQueued
+ _OBJC_IVAR_$_EXSDataConsumerInstance._restartedForMissingClientStore
+ _OBJC_IVAR_$_EXSSyncEngine._removingDelegateKeys
+ _OBJC_IVAR_$_EXSSyncEngineInstance._changeItemDrainQueued
+ _OBJC_IVAR_$_EXSSyncProtocol._drainQueued
+ __OBJC_$_INSTANCE_METHODS_EXSDataManager(Attachments|ChangeItems|Folders|Folders_Private|GraphIDMigration|Items|Items_Private|Migration|StoreReset)
+ __OBJC_$_INSTANCE_METHODS_EXSGSSyncProtocol(ExchangeSync|ExchangeSync1|ExchangeSync2|ExchangeSync3|ExchangeSync4|ExchangeSync5|ExchangeSync6)
+ __OBJC_$_PROTOCOL_CLASS_METHODS_OPT_EXSDataConsumer
+ __OBJC_CLASS_PROTOCOLS_$_EXSGSSyncProtocol(ExchangeSync|ExchangeSync1|ExchangeSync2|ExchangeSync3|ExchangeSync4|ExchangeSync5|ExchangeSync6)
+ ___113-[EXSDataManager(ChangeItems) hasUnpushedDeletionOfDistinguishedFolderType:itemType:pastWatermarkOfChangeSource:]_block_invoke
+ ___51+[EXSDataManager useWriteAheadLogOnConnection:log:]_block_invoke
+ ___61-[EXSAccountManager _removeDelegateForACAccount:delegateKey:]_block_invoke
+ ___61-[EXSSyncEngineInstance checkClientStoresForUnchangedAccount]_block_invoke
+ ___67-[EXSSyncEngine _scheduleRemovalOfDelegateDataSourceForAccountKey:]_block_invoke
+ ___88-[EXSAccountManager addDelegateForACAccount:delegateKey:delegateEmail:delegateFullname:]_block_invoke
+ ___block_descriptor_32_e52_v32?0"PQLConnection"8"PQLStatement"16"NSError"24l
+ ___block_descriptor_40_e8_32s_e29_v16?0"NSMutableDictionary"8l
+ ___block_descriptor_48_e8_32s40s_e29_v16?0"NSMutableDictionary"8l
+ ___swift_memcpy112_8
+ ___swift_memcpy184_8
+ ___swift_memcpy72_8
+ __testLiveACAccountLookup
+ _associated conformance 12ExchangeSync21EXSGSWebPushRecordKeyV8FolderIDVSHAASQ
+ _associated conformance 12ExchangeSync21EXSGSWebPushRecordKeyV8FolderIDVSLAASQ
+ _associated conformance 12ExchangeSync23EXSGSWebPushCoordinatorC9DeleteRun33_0973A609DC8FB4860A2F59A6D0105DD4LLV10StopReasonOSHAASQ
+ _get_enum_tag_for_layout_string SiIegy_Sg
+ _objc_msgSend$_accountEnabledForDataClass:requiringConsumer:
+ _objc_msgSend$_applyDelegatePermission:
+ _objc_msgSend$_delegateAccountKeyForSourceIdentifier:ownerAccountID:
+ _objc_msgSend$_removeDelegateIfStillTracked:
+ _objc_msgSend$_saveParentACAccount:error:
+ _objc_msgSend$_scheduleRemovalOfDelegateDataSourceForAccountKey:
+ _objc_msgSend$_trackedDelegatesToKeepAlongsideStartedAccounts:
+ _objc_msgSend$_updatePrincipalsOfParentWithIdentifier:mutation:
+ _objc_msgSend$checkClientStoresForUnchangedAccount
+ _objc_msgSend$clearCalendarOrganizerHydrationWithDataManager:
+ _objc_msgSend$clientStoreIsMissing
+ _objc_msgSend$containsString:
+ _objc_msgSend$delegateAccountKeyForSourceIdentifier:ownerAccountID:
+ _objc_msgSend$fireDelegatePermissionResolved:
+ _objc_msgSend$hasUnpushedDeletionOfDistinguishedFolderType:itemType:pastWatermarkOfChangeSource:
+ _objc_msgSend$ianaTimeZoneNameForName:
+ _objc_msgSend$isDenialResponseCode:
+ _objc_msgSend$isEqualToDictionary:
+ _objc_msgSend$isOrganizer
+ _objc_msgSend$isOrganizerSpecified
+ _objc_msgSend$isValidJSONObject:
+ _objc_msgSend$liveACAccountWithIdentifier:error:
+ _objc_msgSend$liveStateForDataclass:
+ _objc_msgSend$markCalendarOrganizerHydrationForGraphCutover
+ _objc_msgSend$removeDatabaseFilesAtPath:log:
+ _objc_msgSend$removeDelegateDataSourceForAccountKey:
+ _objc_msgSend$removeDelegateFromAccountId:delegateSourceID:delegateKey:
+ _objc_msgSend$removingDelegateKeys
+ _objc_msgSend$restartIfClientStoreMissingForAccount:
+ _objc_msgSend$restartedForMissingClientStore
+ _objc_msgSend$serverReportedOwnerEmailAddressesForAccountKey:
+ _objc_msgSend$setIsOrganizer:
+ _objc_msgSend$setRemovingDelegateKeys:
+ _objc_msgSend$setRestartedForMissingClientStore:
+ _objc_msgSend$setServerReportedOwnerEmailAddresses:forAccountKey:
+ _objc_msgSend$standardTimeZoneNameForTimeZoneDefinition:
+ _objc_msgSend$stringByTrimmingCharactersInSet:
+ _objc_msgSend$syncProtocol:didResolveDelegatePermission:
+ _objc_msgSend$useWriteAheadLogOnConnection:log:
+ _objc_msgSend$whitespaceAndNewlineCharacterSet
+ _sServerReportedOwnerAddresses
+ _sServerReportedOwnerAddressesLock
+ _symbolic SDyS2SG
+ _symbolic SDySSSaySiGG
+ _symbolic SDySS_____G 12ExchangeSync30EXSGSWebPushSubscriptionRecordV
+ _symbolic SDySuSiG
+ _symbolic SDy_____SDySS_____GG 12ExchangeSync21EXSGSWebPushDataClassO 10Foundation4DateV
+ _symbolic SDy__________G 12ExchangeSync21EXSGSWebPushRecordKeyV4KindO AA0cd12SubscriptionE0V
+ _symbolic SS10externalID_SSSg9changeKeytSg______pIegozo_ s5ErrorP
+ _symbolic SS10externalID_SSSg9changeKeytSg______pIegrzo_ s5ErrorP
+ _symbolic SS10externalID_Si06folderB0t
+ _symbolic SS3key______5valuet 10Foundation4DateV
+ _symbolic SS8folderID_SSSg9changeKeyAB12ownerAddresst
+ _symbolic SS_SaySiGt
+ _symbolic SS_Sit
+ _symbolic SS______t 10Foundation4DateV
+ _symbolic Say_____G 12ExchangeSync21EXSGSWebPushRecordKeyV8FolderIDV
+ _symbolic Say_____G 9GraphSync0aB22CalendarFolderResourceV
+ _symbolic Sb_____c 12ExchangeSync21EXSGSWebPushDataClassO
+ _symbolic ShySSGSg
+ _symbolic _____ 12ExchangeSync16EXSGSCreateTokenO11AdoptedItemV
+ _symbolic _____ 12ExchangeSync21EXSGSChangeSourceBlobO
+ _symbolic _____ 12ExchangeSync21EXSGSWebPushRecordKeyV8FolderIDV
+ _symbolic _____ 12ExchangeSync23EXSGSPushDownsyncReportV
+ _symbolic _____ 12ExchangeSync23EXSGSWebPushCoordinatorC9DeleteRun33_0973A609DC8FB4860A2F59A6D0105DD4LLV
+ _symbolic _____ 12ExchangeSync23EXSGSWebPushCoordinatorC9DeleteRun33_0973A609DC8FB4860A2F59A6D0105DD4LLV10StopReasonO
+ _symbolic _____ 12ExchangeSync28EXSGSWebPushDataClassRecordsV
+ _symbolic _____ 12ExchangeSync30EXSGSSavedDefaultCalendarOwnerO
+ _symbolic _____ 12ExchangeSync30EXSGSWebPushSubscriptionTargetV
+ _symbolic _____ 12ExchangeSync31EXSGSCalendarOrganizerHydrationO
+ _symbolic _____ 12ExchangeSync31EXSGSCalendarOrganizerHydrationO5StateV
+ _symbolic _____ So21EXSLiveDataclassStateV
+ _symbolic _____ So28ESEGrantedDelegatePermissionV
+ _symbolic _____9dataClass_Say_____G9folderIDst 12ExchangeSync21EXSGSWebPushDataClassO AA0cD9RecordKeyV8FolderIDV
+ _symbolic _____Sg 10Foundation8URLErrorV4CodeV
+ _symbolic _____Sg 12ExchangeSync23EXSGSWebPushCoordinatorC9DeleteRun33_0973A609DC8FB4860A2F59A6D0105DD4LLV10StopReasonO
+ _symbolic _____Sg 9GraphSync0aB17TodoTasksResponseV
+ _symbolic _____Sg 9GraphSync0aB21TodoTaskListsResponseV
+ _symbolic _____Sg_ABt 10Foundation8URLErrorV4CodeV
+ _symbolic _____Sg_ABt 12ExchangeSync19EXSGSNoteFolderTreeV4NodeV
+ _symbolic _____Sg_ABt 9GraphSync0aB23RecurrenceRangeResourceV0cD4TypeO
+ _symbolic __________c 12ExchangeSync23EXSGSPushDownsyncReportV AA0cD7RequestV
+ _symbolic _____ySS10externalID_Si06folderB0tG s23_ContiguousArrayStorageC
+ _symbolic _____ySS3key______5valuetG s23_ContiguousArrayStorageC 12ExchangeSync30EXSGSWebPushSubscriptionRecordV
+ _symbolic _____ySSSaySiGG s18_DictionaryStorageC
+ _symbolic _____ySS_SaySiGtG s23_ContiguousArrayStorageC
+ _symbolic _____ySS_SitG s23_ContiguousArrayStorageC
+ _symbolic _____ySS_____G s18_DictionaryStorageC 10Foundation4DateV
+ _symbolic _____ySsG s23_ContiguousArrayStorageC
+ _symbolic _____ySuSiG s18_DictionaryStorageC
+ _symbolic _____ySu_____G s18_DictionaryStorageC So21EXSLiveDataclassStateV
+ _symbolic _____y_____9dataClass_Say_____G9folderIDstG s23_ContiguousArrayStorageC 12ExchangeSync21EXSGSWebPushDataClassO AC0fG9RecordKeyV8FolderIDV
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 12ExchangeSync21EXSGSWebPushRecordKeyV8FolderIDV
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 9GraphSync0dE16LocationResourceV
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 9GraphSync0dE16TodoTaskResourceV
+ _symbolic _____y_____SDySS_____GG s18_DictionaryStorageC 12ExchangeSync21EXSGSWebPushDataClassO 10Foundation4DateV
+ _symbolic _____y_____SgG s23_ContiguousArrayStorageC s5Int64V
+ _symbolic ySicSg
+ _symbolic y_____c So28ESEGrantedDelegatePermissionV
+ _type_layout_string 12ExchangeSync16EXSGSCreateTokenO11AdoptedItemV
+ _type_layout_string 12ExchangeSync21EXSGSWebPushRecordKeyV4KindO
+ _type_layout_string 12ExchangeSync21EXSGSWebPushRecordKeyV8FolderIDV
+ _type_layout_string 12ExchangeSync23EXSGSPushDownsyncReportV
+ _type_layout_string 12ExchangeSync23EXSGSWebPushCoordinatorC9DeleteRun33_0973A609DC8FB4860A2F59A6D0105DD4LLV
+ _type_layout_string 12ExchangeSync30EXSGSWebPushSubscriptionTargetV
+ _type_layout_string 12ExchangeSync31EXSGSCalendarOrganizerHydrationO5StateV
- GCC_except_table101
- GCC_except_table105
- GCC_except_table109
- GCC_except_table111
- GCC_except_table113
- GCC_except_table115
- GCC_except_table117
- GCC_except_table121
- GCC_except_table125
- GCC_except_table134
- GCC_except_table60
- GCC_except_table62
- GCC_except_table74
- GCC_except_table75
- GCC_except_table80
- GCC_except_table89
- GCC_except_table99
- _EXSDefaultsKeyGraphMigration
- __OBJC_$_INSTANCE_METHODS_EXSDataManager(Folders|Folders_Private|Items|Items_Private|Migration|GraphIDMigration|Attachments|StoreReset|ChangeItems)
- __OBJC_$_INSTANCE_METHODS_EXSGSSyncProtocol(ExchangeSync|ExchangeSync|ExchangeSync1|ExchangeSync|ExchangeSync|ExchangeSync1)
- __OBJC_CLASS_PROTOCOLS_$_EXSGSSyncProtocol(ExchangeSync|ExchangeSync|ExchangeSync1|ExchangeSync|ExchangeSync|ExchangeSync1)
- ___swift_memcpy168_8
- ___swift_memcpy97_8
- _associated conformance 12ExchangeSync21EXSGSWebPushRecordKeyV4KindOSLAASQ
- _objc_msgSend$removeDelegateFromAccountId:delegateSourceID:
- _symbolic SS8folderID_SSSg9changeKeyt
- _symbolic __________c 12ExchangeSync24EXSGSPushDownsyncOutcomeO AA0cD7RequestV
- _symbolic _____y___________tG s23_ContiguousArrayStorageC 12ExchangeSync21EXSGSWebPushRecordKeyV4KindO AC0fg12SubscriptionH0V
- _type_layout_string SSSg
CStrings:
+ " — FAILED to apply"
+ "%{public}s could not look for an earlier attempt's item, sending anyway: httpStatus=%{public}s requestID=%{public}s"
+ "%{public}s found %{public}ld tasks for one create token, adopting the first"
+ "(unknown)"
+ ", earlier in this drain)"
+ "-journal"
+ "Change item posted -- coalesced, a drain is already queued"
+ "Couldn't fetch the live ACAccount %{public}@ to update delegate principals: %{public}@ %ld"
+ "Couldn't fetch the live ACAccount for %{public}@: %{public}@ %ld"
+ "Database stays in journal mode %{public}@, not WAL (%ld): %{private}@"
+ "Delegate permission changed for account %{public}@: readOnly=%d"
+ "Delegate permission check for account %{public}@ did not complete (%{public}@ %ld); starting with its current access (readOnly=%{public}d)."
+ "EXSDataConsumerInstance: abandoning a client store restart -- the instance was torn down (or replaced) after the restart's teardown."
+ "EXSDataConsumerInstance: the client store is still missing after a restart; not restarting again until the store is seen again, the data class is turned off, or the instance shuts down."
+ "EXSDataConsumerInstance: the data class is on but its client store is missing; restarting the consumer to recreate it."
+ "EXSSyncEngine: delegate %{public}@ is already being removed."
+ "EXSSyncEngine: removing orphaned delegate source %{public}@ with no delegate record."
+ "Error removing database %{public}@ file (%ld): %{private}@"
+ "Error removing database (%ld): %{private}@"
+ "Expected GraphSyncTodoTaskListsResponse from the task list listing"
+ "Expected GraphSyncTodoTasksResponse from the task listing"
+ "Failed to probe for an unpushed deletion of a distinguished folder: %{public}@ %ld"
+ "Failed to save delegate principals to account %{public}@: %{public}@ %ld"
+ "Graph Sync: Notes cutover could not mark the first round to hydrate every note; it applies the drift skip"
+ "Graph Sync: calendar not found, failed to drop the calendar list cursor folder=%{public}s requestID=%{public}s"
+ "Graph Sync: calendar not found, the next calendar list round re-seeds folder=%{public}s requestID=%{public}s"
+ "Graph Sync: calendar organizer hydration for account %{public}s complete, every pending calendar hydrated"
+ "Graph Sync: calendar organizer hydration for account %{public}s complete, no pending calendar is left"
+ "Graph Sync: calendar organizer hydration for account %{public}s hydrated a calendar, %{public}ld remaining"
+ "Graph Sync: calendar organizer hydration for account %{public}s kept, owner address not confirmed as the identity (%{public}ld calendars pending)"
+ "Graph Sync: calendar organizer hydration marked %{public}ld calendars at cutover for account %{public}s"
+ "Graph Sync: calendar organizer hydration not needed for account %{public}s, owner address matches identity"
+ "Graph Sync: calendar organizer hydration skipped for delegate account %{public}s"
+ "Graph Sync: calendar organizer hydration state did not persist for account %{public}s"
+ "Graph Sync: change source blob key %{public}s did not persist for account %{public}s"
+ "Graph Sync: declining server deletion, %{public}s - itemType %ld account %{public}s item %{public}s"
+ "Graph Sync: default calendar owner not restored for account %{public}s, identity email changed since it was saved"
+ "Graph Sync: default calendar owner recorded for account %{public}s, matchesIdentityEmail=%{public}s"
+ "Graph Sync: default calendar owner restored for account %{public}s, matchesIdentityEmail=%{public}s"
+ "Graph Sync: first notes round after the cutover hydrated every note; the drift skip applies from the next round"
+ "Graph Sync: identity email changed for account %{public}s; default calendar owner will be looked up again"
+ "Graph Sync: numbered task recurrence has no agreed last occurrence; sending the count"
+ "Graph Sync: push looking up the default calendar owner for an unresolved RSVP, account %{public}s"
+ "Graph Sync: reachable edge skipped full pass (recent) oldestAgeSeconds=%{public}lld account=%{public}s"
+ "Graph Sync: throttle gate closed after default calendar retry, parking calendar folder hierarchy sync"
+ "Graph migration cutover housekeeping for account %{public}@: could not mark calendars for the organizer check; the first calendar seed applies the drift skip."
+ "Graph migration terminal purge for account %{public}@: could not clear the calendar organizer hydration marker; continuing."
+ "IsOrganizer"
+ "No access to the delegator's calendars (code: %{public}s)."
+ "No parent ACAccount identifier; not updating delegate principals."
+ "Not removing delegate with source ID %{public}@ from account %{public}@ because it has no record."
+ "Note folder %{public}s moved under %{public}s, whose delete is pending%{public}s"
+ "PRAGMA journal_mode=WAL"
+ "PRAGMA journal_size_limit=32768"
+ "PRAGMA synchronous=NORMAL"
+ "PRAGMA wal_autocheckpoint=1000"
+ "Parent ACAccount %{public}@ is gone; no delegate principals to update."
+ "Push drain coalesced, a drain is already queued"
+ "SELECT 1 FROM exs_change_items WHERE account_id=%ld AND item_type=%ld AND change_type=%ld AND change_source_id GLOB 'DataConsumer-*' AND external_itemID IN (SELECT external_folderID FROM exs_distinguished_folders WHERE account_id=%ld AND folder_type=%ld) AND change_id > COALESCE((SELECT last_change_item_id FROM exs_change_sources WHERE account_id=%ld AND change_source_id=%@), 0) LIMIT 1"
+ "The delegator's calendar is not accessible (response code %ld)."
+ "[EXSDataConsumerInstance processOutstandingChangeItems] -- Coalesced, a drain is already queued"
+ "a deletion of the default calendar is pending (Calendar's teardown)"
+ "calendarOrganizerHydration"
+ "dataclass sync is inactive"
+ "deadline"
+ "defaultCalendarOwner"
+ "live account state disagrees with the snapshot ("
+ "requestFailed"
+ "v16@?0@\"NSMutableDictionary\"8"
+ "wal"
+ "webpush %{public}s deleteFailed subscriptionID=%{public}s dataClass=%{public}s kind=%{public}s httpStatus=%{public}s graphErrorCode=%{public}s error=%{public}s requestID=%{public}s"
+ "webpush health dataClass=%{public}s cleared=%{public}s account=%{public}s"
+ "webpush stage=10b pushRefresh dataClass=%{public}s refreshed=%{public}s narrowed=%{public}ld added=%{public}ld"
+ "webpush stage=2 prune dataClass=%{public}s deleted=%{public}ld dropped=%{public}ld stopped=%{public}s account=%{public}s"
+ "webpush stage=2 prune dataClass=%{public}s skipped=folderListIncomplete gone=%{public}ld account=%{public}s"
- "A time slot is missing a begining time."
- "A time slot is missing an end time."
- "Error removing database: %{public}@"
- "Failed to remove delegate %@ from account %@ with error %@"
- "Failed to save delegate %@ to account %@ with error %@"
- "Graph Sync: declining server deletion, dataclass sync is inactive - itemType %ld account %{public}s item %{public}s"
- "GraphMigration"
- "Not removing delegate with source ID %{public}@ from account %{public}@ because it does not exist."
- "graphMigration"
- "webpush health dataClass=%{public}s cleared=expired account=%{public}s"
- "webpush health dataClass=%{public}s cleared=renewGone account=%{public}s"
- "webpush stage=10b pushRefresh dataClass=%{public}s refreshed=%{public}s narrowed=%{public}ld"
- "webpush teardown deleteFailed subscriptionID=%{public}s dataClass=%{public}s kind=%{public}s httpStatus=%{public}s graphErrorCode=%{public}s error=%{public}s requestID=%{public}s"
```
