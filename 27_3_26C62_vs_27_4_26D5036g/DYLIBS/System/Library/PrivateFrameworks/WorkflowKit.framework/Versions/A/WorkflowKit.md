## WorkflowKit

> `/System/Library/PrivateFrameworks/WorkflowKit.framework/Versions/A/WorkflowKit`

```diff

-5206.0.6.501.0
-  __TEXT.__text: 0x74ecfc
-  __TEXT.__objc_methlist: 0x2c96c
-  __TEXT.__const: 0x26d88
+5301.0.1.0.0
+  __TEXT.__text: 0x753b50
+  __TEXT.__objc_methlist: 0x2cca4
+  __TEXT.__const: 0x26f38
   __TEXT.__dlopen_cstrs: 0xf06
-  __TEXT.__swift5_typeref: 0xdcc8
-  __TEXT.__cstring: 0x5b737
-  __TEXT.__oslogstring: 0x24a1d
-  __TEXT.__constg_swiftt: 0x9fb8
+  __TEXT.__swift5_typeref: 0xdf00
+  __TEXT.__cstring: 0x5b3b2
+  __TEXT.__oslogstring: 0x24ec2
+  __TEXT.__constg_swiftt: 0xa024
   __TEXT.__swift5_reflstr: 0x6928
-  __TEXT.__swift5_fieldmd: 0x80e8
+  __TEXT.__swift5_fieldmd: 0x80f8
   __TEXT.__swift5_builtin: 0x67c
   __TEXT.__swift5_assocty: 0x2320
   __TEXT.__swift5_proto: 0x1c70
-  __TEXT.__swift5_types: 0xbf0
-  __TEXT.__swift5_capture: 0x68b4
-  __TEXT.__swift_as_entry: 0xc34
-  __TEXT.__swift_as_ret: 0xd58
-  __TEXT.__swift_as_cont: 0x163c
+  __TEXT.__swift5_types: 0xbf8
+  __TEXT.__swift5_capture: 0x6884
+  __TEXT.__swift_as_entry: 0xc3c
+  __TEXT.__swift_as_ret: 0xd5c
+  __TEXT.__swift_as_cont: 0x1640
   __TEXT.__swift5_protos: 0x150
   __TEXT.__swift5_mpenum: 0xdc
   __TEXT.__gcc_except_tab: 0x4ce8
-  __TEXT.__ustring: 0x39ec
-  __TEXT.__unwind_info: 0x218c8
-  __TEXT.__eh_frame: 0x25e60
+  __TEXT.__ustring: 0x3ab0
+  __TEXT.__unwind_info: 0x21a58
+  __TEXT.__eh_frame: 0x26058
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x5040
-  __DATA_CONST.__objc_classlist: 0x2490
+  __DATA_CONST.__const: 0x5050
+  __DATA_CONST.__objc_classlist: 0x24b0
   __DATA_CONST.__objc_catlist: 0x3d8
-  __DATA_CONST.__objc_protolist: 0x698
+  __DATA_CONST.__objc_protolist: 0x6a8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x12f50
-  __DATA_CONST.__objc_protorefs: 0x2a0
-  __DATA_CONST.__objc_superrefs: 0x1398
+  __DATA_CONST.__objc_selrefs: 0x13050
+  __DATA_CONST.__objc_protorefs: 0x2b0
+  __DATA_CONST.__objc_superrefs: 0x13a8
   __DATA_CONST.__objc_arraydata: 0x1598
-  __DATA_CONST.__got: 0x5c50
-  __AUTH_CONST.__const: 0x38e38
-  __AUTH_CONST.__cfstring: 0x29880
-  __AUTH_CONST.__objc_const: 0x561d8
+  __DATA_CONST.__got: 0x5cb8
+  __AUTH_CONST.__const: 0x38d80
+  __AUTH_CONST.__cfstring: 0x29be0
+  __AUTH_CONST.__objc_const: 0x56730
   __AUTH_CONST.__objc_dictobj: 0x4d8
   __AUTH_CONST.__objc_intobj: 0x1068
   __AUTH_CONST.__objc_arrayobj: 0x828
   __AUTH_CONST.__objc_doubleobj: 0x20
-  __AUTH_CONST.__auth_got: 0x5190
-  __AUTH.__objc_data: 0xfc28
-  __AUTH.__data: 0x67b0
-  __DATA.__objc_ivar: 0x21b0
-  __DATA.__data: 0xce88
+  __AUTH_CONST.__auth_got: 0x51e8
+  __AUTH.__objc_data: 0xfd80
+  __AUTH.__data: 0x67d0
+  __DATA.__objc_ivar: 0x21e4
+  __DATA.__data: 0xd128
   __DATA.__bss: 0x31550
   __DATA.__common: 0x2cd0
-  __DATA_DIRTY.__objc_data: 0xa710
-  __DATA_DIRTY.__data: 0x1fc8
+  __DATA_DIRTY.__objc_data: 0xa760
+  __DATA_DIRTY.__data: 0x1fa8
   __DATA_DIRTY.__bss: 0x2548
   __DATA_DIRTY.__common: 0x20
   - /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 44312
-  Symbols:   42622
-  CStrings:  12658
+  Functions: 44421
+  Symbols:   42796
+  CStrings:  12663
 
Symbols:
+ +[WFRemotelyCompletedAction supportsSecureCoding]
+ +[WFVolumeFileLocation locationWithSerializedRepresentation:]
+ +[WFVolumeFileLocation mountedVolumeURLWithUUID:]
+ +[WFVolumeFileLocation supportsSecureCoding]
+ +[WFWorkflowReference watchClockAppBundleIdentifierForAssociatedAppBundleIdentifier:actionIdentifiers:]
+ -[WFBackgroundShortcutRunner dispositionForRemoteExecutionAlert:]
+ -[WFBackgroundShortcutRunner presentAlertForRemotelyCompletedAction:completionHandler:]
+ -[WFBackgroundShortcutRunner remotelyCompletedAction]
+ -[WFBackgroundShortcutRunner setRemotelyCompletedAction:]
+ -[WFEnumerationParameter joinsMultipleValuesWithDisjunction]
+ -[WFFilePickerParameter editingWorkflowID]
+ -[WFFilePickerParameter fileValueForURL:]
+ -[WFFilePickerParameter initialDirectoryURL]
+ -[WFFilePickerParameter setEditingWorkflowID:]
+ -[WFFileValue initWithURL:fileLocation:workflowID:]
+ -[WFRemoteExecutionRunRequest acknowledgedAlert]
+ -[WFRemoteExecutionRunRequest setAcknowledgedAlert:]
+ -[WFRemotelyCompletedAction .cxx_destruct]
+ -[WFRemotelyCompletedAction actionIndex]
+ -[WFRemotelyCompletedAction alertButtonTitle]
+ -[WFRemotelyCompletedAction alertMessage]
+ -[WFRemotelyCompletedAction alertTitle]
+ -[WFRemotelyCompletedAction encodeWithCoder:]
+ -[WFRemotelyCompletedAction initWithActionIndex:output:alertTitle:alertMessage:alertButtonTitle:]
+ -[WFRemotelyCompletedAction initWithCoder:]
+ -[WFRemotelyCompletedAction output]
+ -[WFSetSilentModeAction defaultParameterStatesForStaccato]
+ -[WFSetSilentModeAction displayableAppDescriptor]
+ -[WFSetSilentModeAction hiddenParameterKeysForStaccato]
+ -[WFSetSilentModeAction iconBackgroundColorName]
+ -[WFSetSilentModeAction iconSymbolName]
+ -[WFSetSilentModeAction localizedFocusFilterDescriptionWithContext:]
+ -[WFSetSilentModeAction reversibleSettingParameterKey]
+ -[WFSetSilentModeAction skipExecutingInSiri]
+ -[WFSetSilentModeAction staccatoNameOverride]
+ -[WFVolumeFileLocation .cxx_destruct]
+ -[WFVolumeFileLocation description]
+ -[WFVolumeFileLocation encodeWithCoder:]
+ -[WFVolumeFileLocation initWithCoder:]
+ -[WFVolumeFileLocation initWithVolumeUUID:volumeName:relativeSubpath:]
+ -[WFVolumeFileLocation isSupportedOnCurrentPlatform]
+ -[WFVolumeFileLocation resolveLocationWithError:]
+ -[WFVolumeFileLocation serializedRepresentation]
+ -[WFVolumeFileLocation shouldShowUsersDuringDisplay:]
+ -[WFVolumeFileLocation volumeName]
+ -[WFVolumeFileLocation volumeUUID]
+ -[WFWorkflowController firingTriggerIdentifier]
+ -[WFWorkflowController setFiringTriggerIdentifier:]
+ -[WFWorkflowControllerState remotelyCompletedAction]
+ -[WFWorkflowControllerState setRemotelyCompletedAction:]
+ -[WFWorkflowReference attributionIconWithDatabase:]
+ GCC_except_table10011
+ GCC_except_table10017
+ GCC_except_table10036
+ GCC_except_table1014
+ GCC_except_table10202
+ GCC_except_table10237
+ GCC_except_table1027
+ GCC_except_table10270
+ GCC_except_table10297
+ GCC_except_table10304
+ GCC_except_table10306
+ GCC_except_table10308
+ GCC_except_table10356
+ GCC_except_table10361
+ GCC_except_table10401
+ GCC_except_table10404
+ GCC_except_table10407
+ GCC_except_table10410
+ GCC_except_table10676
+ GCC_except_table10692
+ GCC_except_table10738
+ GCC_except_table10957
+ GCC_except_table10984
+ GCC_except_table10999
+ GCC_except_table11054
+ GCC_except_table11198
+ GCC_except_table11288
+ GCC_except_table11294
+ GCC_except_table11297
+ GCC_except_table11300
+ GCC_except_table11303
+ GCC_except_table11306
+ GCC_except_table11309
+ GCC_except_table11312
+ GCC_except_table11316
+ GCC_except_table11325
+ GCC_except_table11332
+ GCC_except_table11337
+ GCC_except_table11340
+ GCC_except_table11343
+ GCC_except_table11346
+ GCC_except_table11349
+ GCC_except_table11352
+ GCC_except_table11355
+ GCC_except_table11358
+ GCC_except_table11361
+ GCC_except_table11364
+ GCC_except_table11367
+ GCC_except_table11472
+ GCC_except_table11642
+ GCC_except_table11802
+ GCC_except_table11817
+ GCC_except_table11823
+ GCC_except_table11825
+ GCC_except_table11830
+ GCC_except_table11861
+ GCC_except_table11874
+ GCC_except_table11881
+ GCC_except_table11935
+ GCC_except_table11972
+ GCC_except_table11986
+ GCC_except_table11990
+ GCC_except_table11992
+ GCC_except_table12091
+ GCC_except_table12107
+ GCC_except_table12205
+ GCC_except_table12264
+ GCC_except_table12317
+ GCC_except_table12346
+ GCC_except_table12401
+ GCC_except_table12412
+ GCC_except_table12462
+ GCC_except_table12464
+ GCC_except_table12479
+ GCC_except_table12638
+ GCC_except_table12700
+ GCC_except_table12731
+ GCC_except_table12810
+ GCC_except_table12886
+ GCC_except_table12943
+ GCC_except_table12948
+ GCC_except_table12963
+ GCC_except_table12970
+ GCC_except_table12971
+ GCC_except_table12972
+ GCC_except_table12981
+ GCC_except_table12992
+ GCC_except_table13155
+ GCC_except_table13178
+ GCC_except_table13181
+ GCC_except_table13183
+ GCC_except_table13240
+ GCC_except_table13252
+ GCC_except_table13256
+ GCC_except_table1328
+ GCC_except_table13460
+ GCC_except_table13528
+ GCC_except_table13772
+ GCC_except_table13813
+ GCC_except_table13942
+ GCC_except_table14045
+ GCC_except_table14050
+ GCC_except_table14059
+ GCC_except_table14062
+ GCC_except_table14110
+ GCC_except_table14139
+ GCC_except_table14150
+ GCC_except_table14152
+ GCC_except_table14165
+ GCC_except_table1418
+ GCC_except_table1423
+ GCC_except_table14359
+ GCC_except_table14379
+ GCC_except_table14390
+ GCC_except_table14404
+ GCC_except_table14407
+ GCC_except_table14576
+ GCC_except_table14603
+ GCC_except_table14699
+ GCC_except_table1611
+ GCC_except_table1618
+ GCC_except_table1620
+ GCC_except_table1622
+ GCC_except_table1624
+ GCC_except_table1626
+ GCC_except_table1629
+ GCC_except_table1631
+ GCC_except_table1633
+ GCC_except_table1716
+ GCC_except_table1730
+ GCC_except_table1735
+ GCC_except_table1737
+ GCC_except_table1739
+ GCC_except_table2022
+ GCC_except_table2105
+ GCC_except_table2213
+ GCC_except_table2223
+ GCC_except_table2446
+ GCC_except_table2456
+ GCC_except_table2462
+ GCC_except_table2547
+ GCC_except_table2664
+ GCC_except_table2695
+ GCC_except_table2770
+ GCC_except_table2811
+ GCC_except_table2919
+ GCC_except_table2922
+ GCC_except_table2936
+ GCC_except_table3004
+ GCC_except_table3037
+ GCC_except_table3054
+ GCC_except_table3060
+ GCC_except_table3112
+ GCC_except_table3122
+ GCC_except_table3130
+ GCC_except_table3138
+ GCC_except_table3166
+ GCC_except_table3211
+ GCC_except_table3491
+ GCC_except_table3531
+ GCC_except_table3536
+ GCC_except_table3569
+ GCC_except_table3587
+ GCC_except_table3591
+ GCC_except_table3653
+ GCC_except_table3664
+ GCC_except_table3666
+ GCC_except_table3669
+ GCC_except_table3771
+ GCC_except_table3779
+ GCC_except_table3785
+ GCC_except_table3789
+ GCC_except_table3790
+ GCC_except_table3933
+ GCC_except_table4058
+ GCC_except_table4062
+ GCC_except_table4438
+ GCC_except_table4548
+ GCC_except_table4622
+ GCC_except_table4636
+ GCC_except_table4655
+ GCC_except_table4663
+ GCC_except_table4813
+ GCC_except_table4957
+ GCC_except_table4963
+ GCC_except_table5015
+ GCC_except_table5029
+ GCC_except_table5091
+ GCC_except_table5162
+ GCC_except_table5189
+ GCC_except_table5195
+ GCC_except_table5298
+ GCC_except_table5307
+ GCC_except_table5368
+ GCC_except_table5423
+ GCC_except_table5431
+ GCC_except_table5433
+ GCC_except_table5471
+ GCC_except_table5480
+ GCC_except_table5481
+ GCC_except_table5545
+ GCC_except_table5625
+ GCC_except_table5631
+ GCC_except_table5634
+ GCC_except_table5640
+ GCC_except_table5642
+ GCC_except_table5644
+ GCC_except_table5649
+ GCC_except_table5655
+ GCC_except_table5657
+ GCC_except_table5661
+ GCC_except_table5665
+ GCC_except_table5920
+ GCC_except_table6063
+ GCC_except_table6096
+ GCC_except_table6172
+ GCC_except_table6184
+ GCC_except_table6297
+ GCC_except_table6381
+ GCC_except_table6547
+ GCC_except_table6597
+ GCC_except_table6618
+ GCC_except_table6869
+ GCC_except_table6870
+ GCC_except_table6871
+ GCC_except_table6872
+ GCC_except_table6873
+ GCC_except_table7013
+ GCC_except_table7014
+ GCC_except_table7080
+ GCC_except_table7084
+ GCC_except_table7085
+ GCC_except_table7088
+ GCC_except_table7094
+ GCC_except_table7099
+ GCC_except_table7104
+ GCC_except_table7105
+ GCC_except_table7109
+ GCC_except_table7159
+ GCC_except_table7164
+ GCC_except_table7222
+ GCC_except_table7238
+ GCC_except_table726
+ GCC_except_table7300
+ GCC_except_table7301
+ GCC_except_table7511
+ GCC_except_table7521
+ GCC_except_table759
+ GCC_except_table7597
+ GCC_except_table7602
+ GCC_except_table762
+ GCC_except_table764
+ GCC_except_table766
+ GCC_except_table770
+ GCC_except_table7816
+ GCC_except_table7819
+ GCC_except_table7897
+ GCC_except_table7898
+ GCC_except_table7935
+ GCC_except_table7991
+ GCC_except_table8040
+ GCC_except_table8185
+ GCC_except_table8196
+ GCC_except_table8315
+ GCC_except_table8324
+ GCC_except_table8336
+ GCC_except_table8394
+ GCC_except_table8405
+ GCC_except_table8407
+ GCC_except_table8409
+ GCC_except_table8410
+ GCC_except_table8899
+ GCC_except_table8936
+ GCC_except_table9002
+ GCC_except_table9044
+ GCC_except_table9105
+ GCC_except_table929
+ GCC_except_table9307
+ GCC_except_table9313
+ GCC_except_table9320
+ GCC_except_table9322
+ GCC_except_table9324
+ GCC_except_table9326
+ GCC_except_table9330
+ GCC_except_table9332
+ GCC_except_table9344
+ GCC_except_table9361
+ GCC_except_table9374
+ GCC_except_table9380
+ GCC_except_table9387
+ GCC_except_table9435
+ GCC_except_table9441
+ GCC_except_table9447
+ GCC_except_table9485
+ GCC_except_table9494
+ GCC_except_table9584
+ GCC_except_table9643
+ GCC_except_table9676
+ GCC_except_table9678
+ GCC_except_table9684
+ GCC_except_table9687
+ GCC_except_table9689
+ GCC_except_table9698
+ GCC_except_table9701
+ GCC_except_table9723
+ GCC_except_table9724
+ GCC_except_table9725
+ GCC_except_table9727
+ GCC_except_table9732
+ GCC_except_table9841
+ _CFGetTypeID
+ _CFUUIDCreateString
+ _CFUUIDGetTypeID
+ _DADiskCreateFromVolumePath
+ _NSURLVolumeIsInternalKey
+ _NSURLVolumeIsRemovableKey
+ _NSURLVolumeLocalizedNameKey
+ _NSURLVolumeNameKey
+ _NSURLVolumeUUIDStringKey
+ _OBJC_CLASS_$_WFRemotelyCompletedAction
+ _OBJC_CLASS_$_WFSetSilentModeAction
+ _OBJC_CLASS_$_WFVolumeFileLocation
+ _OBJC_CLASS_$_WFVolumePickerParameter
+ _OBJC_IVAR_$_WFBackgroundShortcutRunner._remotelyCompletedAction
+ _OBJC_IVAR_$_WFEnumerationParameter._joinsMultipleValuesWithDisjunction
+ _OBJC_IVAR_$_WFFilePickerParameter._editingWorkflowID
+ _OBJC_IVAR_$_WFFilePickerParameter._initialDirectoryURL
+ _OBJC_IVAR_$_WFRemoteExecutionRunRequest._acknowledgedAlert
+ _OBJC_IVAR_$_WFRemotelyCompletedAction._actionIndex
+ _OBJC_IVAR_$_WFRemotelyCompletedAction._alertButtonTitle
+ _OBJC_IVAR_$_WFRemotelyCompletedAction._alertMessage
+ _OBJC_IVAR_$_WFRemotelyCompletedAction._alertTitle
+ _OBJC_IVAR_$_WFRemotelyCompletedAction._output
+ _OBJC_IVAR_$_WFVolumeFileLocation._volumeName
+ _OBJC_IVAR_$_WFVolumeFileLocation._volumeUUID
+ _OBJC_IVAR_$_WFWorkflowControllerState._remotelyCompletedAction
+ _OBJC_METACLASS_$_WFRemotelyCompletedAction
+ _OBJC_METACLASS_$_WFSetSilentModeAction
+ _OBJC_METACLASS_$_WFVolumeFileLocation
+ _OBJC_METACLASS_$_WFVolumePickerParameter
+ _WFFileLocationTypeVolume
+ _WFParameterJoinsMultipleValuesWithDisjunctionKey
+ _WFRemoteExecuteActionIfApplicableReportingAcknowledgedAlert
+ __DATA_WFVolumePickerParameter
+ __METACLASS_DATA_WFVolumePickerParameter
+ __OBJC_$_CLASS_METHODS_WFActionDefinitionRegistry(WorkflowKit|WorkflowKit1|WorkflowKit2|WorkflowKit3|WorkflowKit4|WorkflowKit5|WorkflowKit6|WorkflowKit7|WorkflowKit8|WorkflowKit9|WorkflowKit10|WorkflowKit11|WorkflowKit12|WorkflowKit13|WorkflowKit14|WorkflowKit15|WorkflowKit16|WorkflowKit17|WorkflowKit18|WorkflowKit19|WorkflowKit20|WorkflowKit21|WorkflowKit22|WorkflowKit23|WorkflowKit24|WorkflowKit25|WorkflowKit26|WorkflowKit27|WorkflowKit28|WorkflowKit29|WorkflowKit30|WorkflowKit31|WorkflowKit32|WorkflowKit33|WorkflowKit34|WorkflowKit35|WorkflowKit36|WorkflowKit37|WorkflowKit38|WorkflowKit39|WorkflowKit40|WorkflowKit41|WorkflowKit42|WorkflowKit43|WorkflowKit44|WorkflowKit45|WorkflowKit46|WorkflowKit47|WorkflowKit48|WorkflowKit49|WorkflowKit50|WorkflowKit51|WorkflowKit52|WorkflowKit53|WorkflowKit54|WorkflowKit55|WorkflowKit56|WorkflowKit57|WorkflowKit58|WorkflowKit59|WorkflowKit60|WorkflowKit61|WorkflowKit62|WorkflowKit63|WorkflowKit64|WorkflowKit65|WorkflowKit66)
+ __OBJC_$_CLASS_METHODS_WFEnumerationParameter(WorkflowKit|WorkflowKit1|WFParameterPicker)
+ __OBJC_$_CLASS_METHODS_WFRemotelyCompletedAction
+ __OBJC_$_CLASS_METHODS_WFVolumeFileLocation
+ __OBJC_$_CLASS_PROP_LIST_WFRemotelyCompletedAction
+ __OBJC_$_INSTANCE_METHODS_WFEnumerationParameter(WorkflowKit|WorkflowKit1|WFParameterPicker)
+ __OBJC_$_INSTANCE_METHODS_WFRemotelyCompletedAction
+ __OBJC_$_INSTANCE_METHODS_WFSetSilentModeAction
+ __OBJC_$_INSTANCE_METHODS_WFVolumeFileLocation
+ __OBJC_$_INSTANCE_METHODS_WFVolumePickerParameter(WorkflowKit)
+ __OBJC_$_INSTANCE_VARIABLES_WFRemotelyCompletedAction
+ __OBJC_$_INSTANCE_VARIABLES_WFVolumeFileLocation
+ __OBJC_$_PROP_LIST_WFRemotelyCompletedAction
+ __OBJC_$_PROP_LIST_WFVariableDataSource
+ __OBJC_$_PROP_LIST_WFVolumeFileLocation
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_WFRemoteExecutionAlertHandling
+ __OBJC_$_PROTOCOL_METHOD_TYPES_WFRemoteExecutionAlertHandling
+ __OBJC_$_PROTOCOL_REFS_WFRemoteExecutionAlertHandling
+ __OBJC_CLASS_PROTOCOLS_$_WFEnumerationParameter(WorkflowKit|WorkflowKit1|WFParameterPicker)
+ __OBJC_CLASS_PROTOCOLS_$_WFRemotelyCompletedAction
+ __OBJC_CLASS_PROTOCOLS_$_WFSetSilentModeAction
+ __OBJC_CLASS_RO_$_WFRemotelyCompletedAction
+ __OBJC_CLASS_RO_$_WFSetSilentModeAction
+ __OBJC_CLASS_RO_$_WFVolumeFileLocation
+ __OBJC_LABEL_PROTOCOL_$_WFRemoteExecutionAlertHandling
+ __OBJC_METACLASS_RO_$_WFRemotelyCompletedAction
+ __OBJC_METACLASS_RO_$_WFSetSilentModeAction
+ __OBJC_METACLASS_RO_$_WFVolumeFileLocation
+ __OBJC_PROTOCOL_$_WFRemoteExecutionAlertHandling
+ __OBJC_PROTOCOL_REFERENCE_$_WFRemoteExecutionAlertHandling
+ ___103+[WFWorkflowReference watchClockAppBundleIdentifierForAssociatedAppBundleIdentifier:actionIdentifiers:]_block_invoke
+ ___118-[WFBackgroundShortcutRunner workflowController:handleUnsupportedEnvironmentForAction:currentState:completionHandler:]_block_invoke
+ ___49+[WFVolumeFileLocation mountedVolumeURLWithUUID:]_block_invoke
+ ___87-[WFBackgroundShortcutRunner presentAlertForRemotelyCompletedAction:completionHandler:]_block_invoke
+ ___WFRemoteExecuteActionIfApplicableReportingAcknowledgedAlert_block_invoke
+ ___block_descriptor_40_e8_32bs_e53_v32?0"WFContentCollection"8"WFAlert"16"NSError"24l
+ ___block_descriptor_40_e8_32s_e20_24?0"LNValue"8Q16l
+ ___block_descriptor_56_e8_32s40s48bs_e57_v24?0"WFRemoteExecutionRunRequestResponse"8"NSError"16l
+ ___block_descriptor_64_e8_32s40s48bs_e53_v32?0"WFContentCollection"8"WFAlert"16"NSError"24l
+ _flat unique So21WFWorkflowReferencing_p
+ _kDADiskDescriptionVolumeNameKey
+ _kDADiskDescriptionVolumeUUIDKey
+ _objc_msgSend$acknowledgedAlert
+ _objc_msgSend$actionIndex
+ _objc_msgSend$alertButtonTitle
+ _objc_msgSend$alertMessage
+ _objc_msgSend$alertTitle
+ _objc_msgSend$bundleIdentifierOfSystemShortcutEntryWithToken:error:
+ _objc_msgSend$caseInsensitiveCompare:
+ _objc_msgSend$configuredSystemActionForSystemShortcutWithToken:bundleIdentifier:error:
+ _objc_msgSend$dispositionForRemoteExecutionAlert:
+ _objc_msgSend$editingContext
+ _objc_msgSend$editingWorkflowID
+ _objc_msgSend$firingTriggerIdentifier
+ _objc_msgSend$getResourceValue:forKey:error:
+ _objc_msgSend$initWithActionIndex:output:alertTitle:alertMessage:alertButtonTitle:
+ _objc_msgSend$initWithKey:table:locale:bundleURL:
+ _objc_msgSend$initWithURL:fileLocation:workflowID:
+ _objc_msgSend$initWithVolumeUUID:volumeName:relativeSubpath:
+ _objc_msgSend$isActionRegionallyHidden:
+ _objc_msgSend$isExternalDeviceWithDiskInfo:useDADiskKeys:
+ _objc_msgSend$joinsMultipleValuesWithDisjunction
+ _objc_msgSend$localizedDisjunctiveListOfStrings:
+ _objc_msgSend$mountedVolumeURLWithUUID:
+ _objc_msgSend$mountedVolumeURLsIncludingResourceValuesForKeys:options:
+ _objc_msgSend$moveSystemShortcutEntryWithToken:toBundleIdentifier:configuredSystemAction:error:
+ _objc_msgSend$okButtonWithHandler:preferred:
+ _objc_msgSend$presentAlertForRemotelyCompletedAction:completionHandler:
+ _objc_msgSend$regionallyHiddenActionIdentifiers
+ _objc_msgSend$remotelyCompletedAction
+ _objc_msgSend$setAcknowledgedAlert:
+ _objc_msgSend$setRemotelyCompletedAction:
+ _objc_msgSend$volumeName
+ _symbolic SDy_____SSG 10Foundation4UUIDV
+ _symbolic SDy_____SSG______pIgrzo_ 10Foundation4UUIDV s5ErrorP
+ _symbolic SS______pIgrzo_ s5ErrorP
+ _symbolic Say______pG So21WFWorkflowReferencingP
+ _symbolic So13WFInputActionCm
+ _symbolic So14WFOutputActionCm
+ _symbolic So15WFCommentActionCm
+ _symbolic So15WFNothingActionCm
+ _symbolic So18WFShowResultActionCm
+ _symbolic So19WFRunWorkflowActionCm
+ _symbolic So20WFFiniteRepeatActionCm
+ _symbolic So21WFForEachRepeatActionCm
+ _symbolic So21WFHomeAccessoryActionCm
+ _symbolic So22WFChooseFromMenuActionCm
+ _symbolic So24WFOpenUserActivityActionCm
+ _symbolic So25WFContentItemFilterActionCm
+ _symbolic So26WFHandleCustomIntentActionCm
+ _symbolic So27WFHandleDonatedIntentActionCm
+ _symbolic So29WFContentItemPropertiesActionCm
+ _symbolic So29WFGetHomeAccessoryStateActionCm
+ _symbolic _____ 11WorkflowKit23WFVolumePickerParameterC
+ _symbolic ______SSt 10Foundation4UUIDV
+ _symbolic ______p So21WFWorkflowReferencingP
+ _symbolic _____m 11WorkflowKit19WFConditionalActionC
+ _symbolic _____y_____SSG s17_NativeDictionaryV 10Foundation4UUIDV
+ _symbolic _____y_____SSG s18_DictionaryStorageC 10Foundation4UUIDV
+ _symbolic _____y______SStG s23_ContiguousArrayStorageC 10Foundation4UUIDV
- GCC_except_table10004
- GCC_except_table1013
- GCC_except_table10170
- GCC_except_table10205
- GCC_except_table10238
- GCC_except_table10240
- GCC_except_table1026
- GCC_except_table10265
- GCC_except_table10274
- GCC_except_table10276
- GCC_except_table10324
- GCC_except_table10329
- GCC_except_table10369
- GCC_except_table10372
- GCC_except_table10375
- GCC_except_table10378
- GCC_except_table10644
- GCC_except_table10660
- GCC_except_table10706
- GCC_except_table10925
- GCC_except_table10952
- GCC_except_table10967
- GCC_except_table11022
- GCC_except_table11166
- GCC_except_table11247
- GCC_except_table11253
- GCC_except_table11256
- GCC_except_table11259
- GCC_except_table11262
- GCC_except_table11265
- GCC_except_table11268
- GCC_except_table11271
- GCC_except_table11275
- GCC_except_table11279
- GCC_except_table11284
- GCC_except_table11291
- GCC_except_table11296
- GCC_except_table11299
- GCC_except_table11302
- GCC_except_table11305
- GCC_except_table11308
- GCC_except_table11311
- GCC_except_table11314
- GCC_except_table11317
- GCC_except_table11323
- GCC_except_table11326
- GCC_except_table11431
- GCC_except_table11601
- GCC_except_table11761
- GCC_except_table11776
- GCC_except_table11782
- GCC_except_table11784
- GCC_except_table11789
- GCC_except_table11820
- GCC_except_table11833
- GCC_except_table11840
- GCC_except_table11894
- GCC_except_table11931
- GCC_except_table11945
- GCC_except_table11949
- GCC_except_table11951
- GCC_except_table12050
- GCC_except_table12066
- GCC_except_table12164
- GCC_except_table12223
- GCC_except_table12276
- GCC_except_table12305
- GCC_except_table12360
- GCC_except_table12371
- GCC_except_table12421
- GCC_except_table12423
- GCC_except_table12438
- GCC_except_table12597
- GCC_except_table12659
- GCC_except_table12690
- GCC_except_table12769
- GCC_except_table12804
- GCC_except_table12889
- GCC_except_table12902
- GCC_except_table12907
- GCC_except_table12922
- GCC_except_table12929
- GCC_except_table12931
- GCC_except_table12940
- GCC_except_table12951
- GCC_except_table13099
- GCC_except_table13122
- GCC_except_table13125
- GCC_except_table13127
- GCC_except_table13184
- GCC_except_table13196
- GCC_except_table13200
- GCC_except_table1327
- GCC_except_table13404
- GCC_except_table13472
- GCC_except_table13716
- GCC_except_table13757
- GCC_except_table13886
- GCC_except_table13989
- GCC_except_table13994
- GCC_except_table14003
- GCC_except_table14006
- GCC_except_table14054
- GCC_except_table14083
- GCC_except_table14094
- GCC_except_table14096
- GCC_except_table14109
- GCC_except_table1417
- GCC_except_table1422
- GCC_except_table14303
- GCC_except_table14323
- GCC_except_table14334
- GCC_except_table14348
- GCC_except_table14351
- GCC_except_table14520
- GCC_except_table14547
- GCC_except_table14643
- GCC_except_table1610
- GCC_except_table1617
- GCC_except_table1619
- GCC_except_table1621
- GCC_except_table1623
- GCC_except_table1625
- GCC_except_table1628
- GCC_except_table1630
- GCC_except_table1632
- GCC_except_table1715
- GCC_except_table1729
- GCC_except_table1734
- GCC_except_table1736
- GCC_except_table1738
- GCC_except_table2019
- GCC_except_table2098
- GCC_except_table2206
- GCC_except_table2216
- GCC_except_table2439
- GCC_except_table2449
- GCC_except_table2455
- GCC_except_table2540
- GCC_except_table2657
- GCC_except_table2688
- GCC_except_table2763
- GCC_except_table2804
- GCC_except_table2912
- GCC_except_table2915
- GCC_except_table2929
- GCC_except_table2997
- GCC_except_table3030
- GCC_except_table3047
- GCC_except_table3053
- GCC_except_table3105
- GCC_except_table3115
- GCC_except_table3123
- GCC_except_table3131
- GCC_except_table3159
- GCC_except_table3204
- GCC_except_table3484
- GCC_except_table3524
- GCC_except_table3529
- GCC_except_table3562
- GCC_except_table3580
- GCC_except_table3584
- GCC_except_table3646
- GCC_except_table3657
- GCC_except_table3659
- GCC_except_table3662
- GCC_except_table3764
- GCC_except_table3772
- GCC_except_table3776
- GCC_except_table3778
- GCC_except_table3782
- GCC_except_table3923
- GCC_except_table4046
- GCC_except_table4050
- GCC_except_table4427
- GCC_except_table4536
- GCC_except_table4610
- GCC_except_table4624
- GCC_except_table4643
- GCC_except_table4651
- GCC_except_table4801
- GCC_except_table4939
- GCC_except_table4945
- GCC_except_table5003
- GCC_except_table5017
- GCC_except_table5079
- GCC_except_table5150
- GCC_except_table5177
- GCC_except_table5183
- GCC_except_table5286
- GCC_except_table5295
- GCC_except_table5354
- GCC_except_table5409
- GCC_except_table5417
- GCC_except_table5419
- GCC_except_table5457
- GCC_except_table5466
- GCC_except_table5467
- GCC_except_table5531
- GCC_except_table5611
- GCC_except_table5614
- GCC_except_table5617
- GCC_except_table5620
- GCC_except_table5623
- GCC_except_table5626
- GCC_except_table5630
- GCC_except_table5633
- GCC_except_table5635
- GCC_except_table5641
- GCC_except_table5643
- GCC_except_table5906
- GCC_except_table6049
- GCC_except_table6082
- GCC_except_table6158
- GCC_except_table6170
- GCC_except_table6283
- GCC_except_table6367
- GCC_except_table6533
- GCC_except_table6583
- GCC_except_table6604
- GCC_except_table6841
- GCC_except_table6842
- GCC_except_table6843
- GCC_except_table6844
- GCC_except_table6845
- GCC_except_table6985
- GCC_except_table6986
- GCC_except_table7048
- GCC_except_table7052
- GCC_except_table7053
- GCC_except_table7056
- GCC_except_table7062
- GCC_except_table7067
- GCC_except_table7072
- GCC_except_table7073
- GCC_except_table7077
- GCC_except_table7127
- GCC_except_table7132
- GCC_except_table7190
- GCC_except_table7206
- GCC_except_table725
- GCC_except_table7268
- GCC_except_table7269
- GCC_except_table7479
- GCC_except_table7489
- GCC_except_table7565
- GCC_except_table7570
- GCC_except_table758
- GCC_except_table761
- GCC_except_table763
- GCC_except_table765
- GCC_except_table769
- GCC_except_table7784
- GCC_except_table7787
- GCC_except_table7865
- GCC_except_table7866
- GCC_except_table7903
- GCC_except_table7959
- GCC_except_table8008
- GCC_except_table8153
- GCC_except_table8164
- GCC_except_table8283
- GCC_except_table8292
- GCC_except_table8304
- GCC_except_table8362
- GCC_except_table8373
- GCC_except_table8375
- GCC_except_table8377
- GCC_except_table8378
- GCC_except_table8867
- GCC_except_table8904
- GCC_except_table8970
- GCC_except_table9012
- GCC_except_table9073
- GCC_except_table9275
- GCC_except_table928
- GCC_except_table9281
- GCC_except_table9288
- GCC_except_table9290
- GCC_except_table9292
- GCC_except_table9294
- GCC_except_table9298
- GCC_except_table9300
- GCC_except_table9312
- GCC_except_table9316
- GCC_except_table9329
- GCC_except_table9342
- GCC_except_table9355
- GCC_except_table9403
- GCC_except_table9409
- GCC_except_table9415
- GCC_except_table9453
- GCC_except_table9462
- GCC_except_table9552
- GCC_except_table9611
- GCC_except_table9644
- GCC_except_table9646
- GCC_except_table9652
- GCC_except_table9655
- GCC_except_table9657
- GCC_except_table9659
- GCC_except_table9666
- GCC_except_table9669
- GCC_except_table9692
- GCC_except_table9693
- GCC_except_table9695
- GCC_except_table9700
- GCC_except_table9809
- GCC_except_table9979
- GCC_except_table9985
- _WFAppleIntelligenceActionIsHiddenForRegion
- __OBJC_$_CLASS_METHODS_WFActionDefinitionRegistry(WorkflowKit|WorkflowKit1|WorkflowKit2|WorkflowKit3|WorkflowKit4|WorkflowKit5|WorkflowKit6|WorkflowKit7|WorkflowKit8|WorkflowKit9|WorkflowKit10|WorkflowKit11|WorkflowKit12|WorkflowKit13|WorkflowKit14|WorkflowKit15|WorkflowKit16|WorkflowKit17|WorkflowKit18|WorkflowKit19|WorkflowKit20|WorkflowKit21|WorkflowKit22|WorkflowKit23|WorkflowKit24|WorkflowKit25|WorkflowKit26|WorkflowKit27|WorkflowKit28|WorkflowKit29|WorkflowKit30|WorkflowKit31|WorkflowKit32|WorkflowKit33|WorkflowKit34|WorkflowKit35|WorkflowKit36|WorkflowKit37|WorkflowKit38|WorkflowKit39|WorkflowKit40|WorkflowKit41|WorkflowKit42|WorkflowKit43|WorkflowKit44|WorkflowKit45|WorkflowKit46|WorkflowKit47|WorkflowKit48|WorkflowKit49|WorkflowKit50|WorkflowKit51|WorkflowKit52|WorkflowKit53|WorkflowKit54|WorkflowKit55|WorkflowKit56|WorkflowKit57|WorkflowKit58|WorkflowKit59|WorkflowKit60|WorkflowKit61|WorkflowKit62|WorkflowKit63|WorkflowKit64|WorkflowKit65|WorkflowKit66|WorkflowKit67|WorkflowKit68)
- __OBJC_$_INSTANCE_METHODS_WFEnumerationParameter(WorkflowKit|WFParameterPicker)
- __OBJC_CLASS_PROTOCOLS_$_WFEnumerationParameter(WorkflowKit|WFParameterPicker)
- ___block_descriptor_40_e8_32s_e40_"<WFParameterState>"24?0"LNValue"8Q16l
- ___block_descriptor_48_e8_32s40bs_e57_v24?0"WFRemoteExecutionRunRequestResponse"8"NSError"16l
- _objc_msgSend$isActionHiddenDueToRegionalPolicy
- _symbolic Shy_____G 10Foundation4UUIDV
- _symbolic Shy_____GIegr_ 16GenerativeModels0aB12AvailabilityV0C0O15UnavailableInfoV0D6ReasonO
- _symbolic Shy_____G______pIgrzo_ 10Foundation4UUIDV s5ErrorP
- _symbolic _____ 16GenerativeModels0aB12AvailabilityV0C0O15UnavailableInfoV
- _symbolic _____y_____G s11_SetStorageC 10Foundation4UUIDV
CStrings:
+ "%s Acknowledging alert (%{public}@) without presenting it, the user interface will show it later"
+ "%s Failed to load possible states for parameter: %@ with error: %@"
+ "%s ToolKit client dropped a dialog request of type %{public}@ without implementing a ToolDialogHandler"
+ "%s Unable to present alert (%{public}@), cancelling it and failing the run request"
+ "%s Volume %@ (%@) is not mounted"
+ "%{public}@ already finished remotely, showing its result instead of running it again"
+ "%{public}@ finished remotely with an alert that can't be shown here, handing off"
+ "-[WFDialogTransformer handleUIRequestResponse:error:forRequest:shouldFailoverToLocalUI:completionHandler:]"
+ "-[WFVolumeFileLocation resolveLocationWithError:]"
+ "<%@: %p, volumeUUID: %@, volumeName: %@, relativeSubpath: %@>"
+ "EnhancedSiri is disabled and the legacy partner is not offerable, not showing v2 entry for legacy partner"
+ "EnhancedSiri is disabled and the legacy partner is offerable, showing v2 entry for legacy partner"
+ "Failed to create Disk Arbitration session."
+ "Failed to move a System Shortcut Entry to %{public}s: %@"
+ "Failed to read volume UUID for %{sensitive}s"
+ "Failed to retrieve disk description."
+ "Fetch System Shortcut bundle identifier"
+ "Fetch all System Shortcut bundle identifiers"
+ "Hiding Apple Intelligence section from drawer because Apple Intelligence actions are unavailable in this region"
+ "Hiding Use Model action because regional model access is disabled"
+ "Hiding legacy Montara partner from TopHits because it is not offerable"
+ "JoinsMultipleValuesWithDisjunction"
+ "Legacy partner not offerable because its availability is unknown"
+ "Legacy partner not offerable because the Montara use case is disabled"
+ "Legacy partner not offerable for reasons: %s"
+ "Localizable"
+ "Move System Shortcut Entry"
+ "Moved a System Shortcut Entry from %{public}s to %{public}s when its widget first ran"
+ "Moving System Shortcut Entry %{public}s"
+ "Red"
+ "Silent Mode"
+ "Stopwatch"
+ "The drive isn’t connected."
+ "The shortcut couldn’t continue because a dialog couldn’t be presented."
+ "Timer"
+ "Turn Silent Mode on or off while in this Focus."
+ "WFVolumeFileLocation.m"
+ "Web Knowledge will be unavailable because this device is regionally restricted"
+ "WorldClock"
+ "alertButtonTitle"
+ "alertMessage"
+ "alertTitle"
+ "bell.slash.fill"
+ "com.apple.NanoAlarm"
+ "com.apple.NanoStopwatch"
+ "com.apple.NanoWorldClock"
+ "com.apple.clock"
+ "com.apple.clock."
+ "com.apple.mobiletimer-framework."
+ "com.apple.mobiletimer."
+ "com.apple.private.NanoTimer"
+ "remotelyCompletedAction"
+ "v32@?0@\"WFContentCollection\"8@\"WFAlert\"16@\"NSError\"24"
+ "volumeName"
- "@\"<WFParameterState>\"24@?0@\"LNValue\"8Q16"
- "Apple Intelligence reported as disabled because the China additional policy applies"
- "CloudApp URL"
- "CloudApp URLs"
- "CloudApp URLs (Default Output Name)"
- "Content (WFInput)"
- "EnhancedSiri is disabled and Montara is unavailable, not showing v2 entry for legacy partner"
- "EnhancedSiri is disabled but Montara is available, showing v2 entry for legacy partner"
- "Fetch all System Shortcut tokens"
- "Hiding Montara from TopHits: Montara availability: %s"
- "Legacy Montara from TopHits marked unavailable for reasons: %s"
- "Link Privacy"
- "Link Privacy (WFCloudAppPrivacyType)"
- "Private (WFCloudAppPrivacyType)"
- "Public (WFCloudAppPrivacyType)"
- "Send via Messenger"
- "Send via Messenger (Action Name)"
- "Sends the input via Facebook Messenger"
- "Upload ${WFInput}"
- "Upload ${WFInput} (Parameter Summary)"
- "Upload to CloudApp"
- "Upload to CloudApp (Action Name)"
- "Uploads the input to CloudApp and returns the CloudApp URL."
- "WFChooseFromMenuAction"
- "WFCloudAppPrivacyType"
- "WFCloudAppUploadAction"
- "WFConditionalAction"
- "WFContentItemFilterAction"
- "WFContentItemPropertiesAction"
- "WFFBMessengerSendAction"
- "WFFiniteRepeatAction"
- "WFForEachRepeatAction"
- "WFGetHomeAccessoryStateAction"
- "WFHandleCustomIntentAction"
- "WFHandleDonatedIntentAction"
- "WFHomeAccessoryAction"
- "WFOpenUserActivityAction"
- "WFRunWorkflowAction"
- "WFShowResultAction"
- "WFUnavailableResource"
- "Web Knowledge will be unavailable because this is a Chinese-region device"
- "com.compuserve.gif"
- "com.facebook.Messenger"
- "is.workflow.actions.cloudapp.upload"
- "is.workflow.actions.cloudapp.upload - Parameter Enumeration Item for action, parameter: Link Privacy"
- "is.workflow.actions.cloudapp.upload - Parameter label for action"
- "is.workflow.actions.cloudapp.upload - Parameter placeholder for action, parameter Content"
- "is.workflow.actions.facebook.messenger.send"
- "messenger|facebook|fb|send|text|gif|image|video"
```
