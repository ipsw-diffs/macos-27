## Contacts

> `/System/Library/Frameworks/Contacts.framework/Versions/A/Contacts`

```diff

-3846.300.54.0.0
-  __TEXT.__text: 0x1eb82c
-  __TEXT.__objc_methlist: 0x1b8c8
-  __TEXT.__const: 0x49f0
+3846.400.11.0.0
+  __TEXT.__text: 0x2045b8
+  __TEXT.__objc_methlist: 0x1b960
+  __TEXT.__const: 0x4d38
   __TEXT.__gcc_except_tab: 0x328c
-  __TEXT.__cstring: 0xcdc9
+  __TEXT.__cstring: 0xcf99
   __TEXT.__dlopen_cstrs: 0xa44
-  __TEXT.__oslogstring: 0xd0ea
+  __TEXT.__oslogstring: 0xd33d
   __TEXT.__ustring: 0xe
-  __TEXT.__constg_swiftt: 0x12d4
-  __TEXT.__swift5_typeref: 0x1867
-  __TEXT.__swift5_reflstr: 0xec2
-  __TEXT.__swift5_fieldmd: 0x11f8
+  __TEXT.__constg_swiftt: 0x14d4
+  __TEXT.__swift5_typeref: 0x1c0b
+  __TEXT.__swift5_reflstr: 0x1022
+  __TEXT.__swift5_fieldmd: 0x1328
   __TEXT.__swift5_builtin: 0xc8
   __TEXT.__swift5_assocty: 0x2e0
-  __TEXT.__swift5_proto: 0x298
-  __TEXT.__swift5_types: 0x130
+  __TEXT.__swift5_proto: 0x2a0
+  __TEXT.__swift5_types: 0x140
   __TEXT.__swift5_mpenum: 0x20
-  __TEXT.__swift5_capture: 0x758
+  __TEXT.__swift5_capture: 0x81c
   __TEXT.__swift_as_entry: 0x70
   __TEXT.__swift_as_ret: 0x60
   __TEXT.__swift_as_cont: 0x98
-  __TEXT.__unwind_info: 0xb2a8
-  __TEXT.__eh_frame: 0x30c0
+  __TEXT.__unwind_info: 0xb648
+  __TEXT.__eh_frame: 0x35e8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x2cd0
+  __DATA_CONST.__const: 0x2d20
   __DATA_CONST.__objc_classlist: 0x1158
   __DATA_CONST.__objc_catlist: 0x60
   __DATA_CONST.__objc_protolist: 0x328
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xa3b8
+  __DATA_CONST.__objc_selrefs: 0xa450
   __DATA_CONST.__objc_protorefs: 0xf0
   __DATA_CONST.__objc_superrefs: 0x980
   __DATA_CONST.__objc_arraydata: 0x348
-  __DATA_CONST.__got: 0x1b80
-  __AUTH_CONST.__const: 0xd121
-  __AUTH_CONST.__cfstring: 0xe240
-  __AUTH_CONST.__objc_const: 0x2c540
+  __DATA_CONST.__got: 0x1c38
+  __AUTH_CONST.__const: 0xd449
+  __AUTH_CONST.__cfstring: 0xe2a0
+  __AUTH_CONST.__objc_const: 0x2c790
   __AUTH_CONST.__objc_intobj: 0x600
   __AUTH_CONST.__objc_arrayobj: 0x1f8
   __AUTH_CONST.__objc_dictobj: 0x230
-  __AUTH_CONST.__auth_got: 0x12d8
-  __AUTH.__objc_data: 0x5560
-  __AUTH.__data: 0x808
-  __DATA.__objc_ivar: 0x1230
-  __DATA.__data: 0x3940
-  __DATA.__bss: 0x6360
+  __AUTH_CONST.__auth_got: 0x14b8
+  __AUTH.__objc_data: 0x5660
+  __AUTH.__data: 0x980
+  __DATA.__objc_ivar: 0x1238
+  __DATA.__data: 0x3cd0
+  __DATA.__bss: 0x6460
   __DATA.__common: 0x98
   __DATA_DIRTY.__objc_data: 0x6368
-  __DATA_DIRTY.__data: 0x50
+  __DATA_DIRTY.__data: 0x58
   __DATA_DIRTY.__bss: 0xea0
   - /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 13714
-  Symbols:   23651
-  CStrings:  3361
+  Functions: 13949
+  Symbols:   23757
+  CStrings:  3380
 
Symbols:
+ +[CNChangeHistory changedPropertyKeysFromDecodedObject:]
+ +[CNChangeHistory mergedChangedPropertyKeys:with:]
+ -[CNChangeHistoryContactChange changeBySettingChangedPropertyKeys:]
+ -[CNChangeHistoryContactChange changedPropertyKeys]
+ -[CNChangeHistoryContactChange initWithIdentifier:changeType:changeAnchor:changeID:externalID:imagesChanged:linkToPersonUUID:personLinkUUID:changedPropertyKeys:]
+ -[CNChangeHistoryContactChange setChangedPropertyKeys:]
+ -[CNChangeHistoryEventFactory updateContactEventWithContact:imagesChanged:changedPropertyKeys:]
+ -[CNChangeHistoryEventFactory updateContactEventWithContactIdentifier:imagesChanged:changedPropertyKeys:]
+ -[CNChangeHistoryUpdateContactEvent changedPropertyKeys]
+ -[CNChangeHistoryUpdateContactEvent eventBySettingChangedPropertyKeys:]
+ -[CNChangeHistoryUpdateContactEvent initWithContact:contactIdentifier:imagesChanged:changedPropertyKeys:]
+ -[CNChangeHistoryUpdateContactEvent initWithContact:imagesChanged:changedPropertyKeys:]
+ -[CNChangeHistoryUpdateContactEvent initWithContactIdentifier:imagesChanged:changedPropertyKeys:]
+ _NSDeletedObjectsKey
+ _NSUpdatedObjectsKey
+ _OBJC_CLASS_$_CNInhibitor
+ _OBJC_CLASS_$_NSManagedObjectContext
+ _OBJC_CLASS_$_OS_dispatch_queue
+ _OBJC_IVAR_$_CNChangeHistoryContactChange._changedPropertyKeys
+ _OBJC_IVAR_$_CNChangeHistoryUpdateContactEvent._changedPropertyKeys
+ __IVARS__TtC8Contacts21PreparedMergeRegistry
+ __IVARS__TtC8Contacts22CoalescingSerialRunner
+ ___swift_closure_destructor.59Tm
+ ___unnamed_13
+ ___unnamed_17
+ __objc_autoreleasePoolPop
+ __objc_autoreleasePoolPush
+ _associated conformance 8Contacts09DuplicateA7ManagerC24CompactContactIdentifierOSHAASQ
+ _objc_msgSend$__swift_objectForKeyedSubscript:
+ _objc_msgSend$changeBySettingChangedPropertyKeys:
+ _objc_msgSend$changedPropertyKeys
+ _objc_msgSend$changedPropertyKeysFromDecodedObject:
+ _objc_msgSend$eventBySettingChangedPropertyKeys:
+ _objc_msgSend$initWithContact:contactIdentifier:imagesChanged:changedPropertyKeys:
+ _objc_msgSend$initWithContact:imagesChanged:changedPropertyKeys:
+ _objc_msgSend$initWithContactIdentifier:imagesChanged:changedPropertyKeys:
+ _objc_msgSend$initWithIdentifier:changeType:changeAnchor:changeID:externalID:imagesChanged:linkToPersonUUID:personLinkUUID:changedPropertyKeys:
+ _objc_msgSend$initWithPattern:options:error:
+ _objc_msgSend$linkedContactIdentifiers
+ _objc_msgSend$mergeChangesFromRemoteContextSave:intoContexts:
+ _objc_msgSend$mergedChangedPropertyKeys:with:
+ _objc_msgSend$os_transactionInhibitorWithLabel:
+ _objc_msgSend$reset
+ _objc_msgSend$setLinkedContactIdentifiers:
+ _objc_msgSend$setReturnsDistinctResults:
+ _objc_msgSend$stringByReplacingMatchesInString:options:range:withTemplate:
+ _objc_msgSend$systemUptime
+ _objc_msgSend$updateContactEventWithContact:imagesChanged:changedPropertyKeys:
+ _objc_msgSend$updateContactEventWithContactIdentifier:imagesChanged:changedPropertyKeys:
+ _qos_class_self
+ _swift_getEnumCaseMultiPayload
+ _swift_getFunctionTypeMetadata1
+ _swift_unexpectedError
+ _swift_unknownObjectWeakAssign
+ _swift_unknownObjectWeakDestroy
+ _swift_unknownObjectWeakInit
+ _swift_unknownObjectWeakLoadStrong
+ _symbolic B0
+ _symbolic G0R0_
+ _symbolic SDySSx5value_Si10mergeCounttG
+ _symbolic SDySaySSGSayShySSGG8prepared_Si10openMergestG
+ _symbolic SS_SaySo17NSManagedObjectIDCGt
+ _symbolic SS_Sit
+ _symbolic SS_So16CNMutableContactCt
+ _symbolic SS_So9CNContactCt
+ _symbolic SS______t 8Contacts16ManagedDuplicateC
+ _symbolic Say_____G 8Contacts09DuplicateA7ManagerC13NameHashEntryV
+ _symbolic Say_____G So17OS_dispatch_queueC8DispatchE10AttributesV
+ _symbolic SayyxcG
+ _symbolic SbIegn_
+ _symbolic SbIegr_
+ _symbolic SdSg
+ _symbolic So16CNMutableContactC_Sit
+ _symbolic So17OS_dispatch_queueC
+ _symbolic _____ 8Contacts09DuplicateA7ManagerC13NameHashEntryV
+ _symbolic _____ 8Contacts09DuplicateA7ManagerC24CompactContactIdentifierO
+ _symbolic _____ 8Contacts21PreparedMergeRegistryC
+ _symbolic _____ 8Contacts22CoalescingSerialRunnerC
+ _symbolic _____ 8Dispatch0A3QoSV0B6SClassO
+ _symbolic _____Sg 10Foundation4UUIDV
+ _symbolic _____Sg 8Dispatch0A3QoSV0B6SClassO
+ _symbolic _____SgXw 8Contacts16ManagedDuplicateC
+ _symbolic ______AAt 8Contacts09DuplicateA7ManagerC24CompactContactIdentifierO
+ _symbolic ______SaySo16CNMutableContactCG______Sg_____Sgtt 8Contacts16ManagedDuplicateC AC17SelectedImageDataV AC0d6PosterF0V
+ _symbolic ______p 10Foundation15ContiguousBytesP
+ _symbolic _____yS2iG s18_DictionaryStorageC
+ _symbolic _____ySSSaySo17NSManagedObjectIDCGG s18_DictionaryStorageC
+ _symbolic _____ySSSiG s18_DictionaryStorageC
+ _symbolic _____ySSSo16CNMutableContactCG s18_DictionaryStorageC
+ _symbolic _____ySSSo9CNContactCG s18_DictionaryStorageC
+ _symbolic _____ySS_SaySo17NSManagedObjectIDCGtG s23_ContiguousArrayStorageC
+ _symbolic _____ySS_SitG s23_ContiguousArrayStorageC
+ _symbolic _____ySS_So16CNMutableContactCtG s23_ContiguousArrayStorageC
+ _symbolic _____ySS_So9CNContactCtG s23_ContiguousArrayStorageC
+ _symbolic _____ySS_____4data_SS14cropRectStringtG s18_DictionaryStorageC 10Foundation4DataV
+ _symbolic _____ySS_____5value_Si10mergeCounttG s18_DictionaryStorageC 8Contacts16ManagedDuplicateC
+ _symbolic _____ySS_____G s18_DictionaryStorageC 10Foundation4DataV
+ _symbolic _____ySS______tG s23_ContiguousArrayStorageC 8Contacts16ManagedDuplicateC
+ _symbolic _____ySaySSGG s23_ContiguousArrayStorageC
+ _symbolic _____ySaySSGSayShySSGG8prepared_Si10openMergestG s18_DictionaryStorageC
+ _symbolic _____ySbG 8Contacts22CoalescingSerialRunnerC
+ _symbolic _____ySbG s23_ContiguousArrayStorageC
+ _symbolic _____yShySSGG s23_ContiguousArrayStorageC
+ _symbolic _____ySo16CNMutableContactCSiG s18_DictionaryStorageC
+ _symbolic _____ySo16CNMutableContactC_SitG s23_ContiguousArrayStorageC
+ _symbolic _____y_____G 8Contacts21PreparedMergeRegistryC AA16ManagedDuplicateC
+ _symbolic _____y_____G s16PartialRangeFromV SS5IndexV
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 8Contacts09DuplicateD7ManagerC13NameHashEntryV
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 8Contacts09DuplicateD7ManagerC24CompactContactIdentifierO
+ _symbolic _____yxG 8Contacts22CoalescingSerialRunnerC
+ _symbolic _____yySbcG s23_ContiguousArrayStorageC
+ _symbolic xIegn_
+ _symbolic xIegr_
+ _symbolic yyc
- -[CNChangeHistoryUpdateContactEvent initWithContact:contactIdentifier:imagesChanged:]
- ___swift_closure_destructor.32Tm
- _objc_msgSend$backgroundScheduler
- _objc_msgSend$initWithContact:contactIdentifier:imagesChanged:
- _objc_msgSend$initWithContactIdentifier:imagesChanged:
- _symbolic ShySo16CNMutableContactCG
- _symbolic _____yShySo16CNMutableContactCGG s23_ContiguousArrayStorageC
- _symbolic ytSg
CStrings:
+ "Contacts/DuplicateContacts.swift"
+ "Could not create task context"
+ "Could not fetch Me contact; will look it up per duplicate. %s"
+ "Could not fetch contacts for %ld cohorts: %s"
+ "Could not get view context for container."
+ "Could not mark superseded duplicates unavailable. Exiting refresh. "
+ "Could not mark unconfirmed duplicates unavailable after a failed refresh. %s"
+ "Could not save cohort images and posters"
+ "Could not save cohort images and posters %s"
+ "Could not save cohort images and posters. Will not merge. %s"
+ "Error saving refreshed duplicates. Exiting refresh. "
+ "Found %ld contacts with shared names to check for duplicates in %ld batches"
+ "Ignoring changedPropertyKeys of unexpected type %{public}@"
+ "Ignoring changedPropertyKeys with a member of unexpected type %{public}@"
+ "Marked %ld superseded duplicates unavailable"
+ "No persisted cohort to save images and posters for %ld contacts; a refresh replaced them"
+ "No prepared merge for %ld signatures; the merge steps were called out of order"
+ "Refreshed %ld duplicates"
+ "Skipping contact fetched without the keys matchingNameKey(for:) needs"
+ "_changedPropertyKeys"
+ "changedPropertyKeys"
+ "com.apple.contacts.deduplication.refresh"
+ "com.apple.contacts.posters.api.fetch"
+ "isAvailable = TRUE AND ANY cohorts.identifier IN %@"
+ "isAvailable = TRUE AND signature IN %@"
+ "saveCohortImagesAndPosters"
+ "value mergeCount "
- "Could not determine size of address book. Will analyze out of process  %s"
- "Error saving refreshed duplicates. %s"
- "Found %ld possible duplicate contacts to refresh"
- "NOT (identifier IN %@)"
- "Successfully refreshed %ld duplicates"
- "There was an unknown problem updating cohort availability."
- "Will defer duplicates analysis while in process."
- "isAvailable = TRUE AND NOT (signature IN %@)"
```
