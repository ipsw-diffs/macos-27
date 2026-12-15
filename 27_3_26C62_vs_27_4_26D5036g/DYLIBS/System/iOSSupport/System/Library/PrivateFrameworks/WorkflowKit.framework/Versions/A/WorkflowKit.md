## WorkflowKit

> `/System/iOSSupport/System/Library/PrivateFrameworks/WorkflowKit.framework/Versions/A/WorkflowKit`

```diff

-5206.0.6.501.0
-  __TEXT.__text: 0x66bf3c
-  __TEXT.__objc_methlist: 0x2a43c
-  __TEXT.__const: 0x23fd0
+5301.0.1.0.0
+  __TEXT.__text: 0x66fb04
+  __TEXT.__objc_methlist: 0x2a74c
+  __TEXT.__const: 0x24100
   __TEXT.__dlopen_cstrs: 0xc2b
-  __TEXT.__swift5_typeref: 0xc8f8
-  __TEXT.__cstring: 0x56b89
-  __TEXT.__oslogstring: 0x225a0
-  __TEXT.__constg_swiftt: 0x988c
+  __TEXT.__swift5_typeref: 0xcb4e
+  __TEXT.__cstring: 0x567df
+  __TEXT.__oslogstring: 0x22984
+  __TEXT.__constg_swiftt: 0x98c8
   __TEXT.__swift5_reflstr: 0x6248
-  __TEXT.__swift5_fieldmd: 0x7918
+  __TEXT.__swift5_fieldmd: 0x7928
   __TEXT.__swift5_builtin: 0x5a0
   __TEXT.__swift5_assocty: 0x21d0
   __TEXT.__swift5_proto: 0x1a94
-  __TEXT.__swift5_types: 0xb3c
-  __TEXT.__swift5_capture: 0x6120
+  __TEXT.__swift5_types: 0xb40
+  __TEXT.__swift5_capture: 0x60d0
   __TEXT.__swift_as_entry: 0xafc
   __TEXT.__swift_as_ret: 0xc10
   __TEXT.__swift_as_cont: 0x13d4
   __TEXT.__swift5_protos: 0x14c
   __TEXT.__swift5_mpenum: 0xa0
   __TEXT.__gcc_except_tab: 0x4708
-  __TEXT.__ustring: 0x3bfe
-  __TEXT.__unwind_info: 0x1ecb8
-  __TEXT.__eh_frame: 0x204dc
+  __TEXT.__ustring: 0x3c8c
+  __TEXT.__unwind_info: 0x1e918
+  __TEXT.__eh_frame: 0x20634
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0xe420
-  __DATA_CONST.__objc_classlist: 0x2290
+  __DATA_CONST.__const: 0xe480
+  __DATA_CONST.__objc_classlist: 0x22b0
   __DATA_CONST.__objc_catlist: 0x3d8
-  __DATA_CONST.__objc_protolist: 0x630
+  __DATA_CONST.__objc_protolist: 0x640
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x122b0
-  __DATA_CONST.__objc_protorefs: 0x258
-  __DATA_CONST.__objc_superrefs: 0x1280
+  __DATA_CONST.__objc_selrefs: 0x12398
+  __DATA_CONST.__objc_protorefs: 0x268
+  __DATA_CONST.__objc_superrefs: 0x1290
   __DATA_CONST.__objc_arraydata: 0x1418
-  __DATA_CONST.__got: 0x52d8
-  __AUTH_CONST.__const: 0x2a428
-  __AUTH_CONST.__cfstring: 0x276a0
-  __AUTH_CONST.__objc_const: 0x515d8
+  __DATA_CONST.__got: 0x5308
+  __AUTH_CONST.__const: 0x2a248
+  __AUTH_CONST.__cfstring: 0x27a00
+  __AUTH_CONST.__objc_const: 0x51b20
   __AUTH_CONST.__objc_dictobj: 0x4b0
   __AUTH_CONST.__objc_intobj: 0xfa8
   __AUTH_CONST.__objc_arrayobj: 0x7f8
   __AUTH_CONST.__objc_doubleobj: 0x20
-  __AUTH_CONST.__auth_got: 0x4bb8
-  __AUTH.__objc_data: 0xe5d0
-  __AUTH.__data: 0x62c8
-  __DATA.__objc_ivar: 0x1ff4
-  __DATA.__data: 0xc010
+  __AUTH_CONST.__auth_got: 0x4be0
+  __AUTH.__objc_data: 0xe728
+  __AUTH.__data: 0x62e8
+  __DATA.__objc_ivar: 0x2028
+  __DATA.__data: 0xc1a0
   __DATA.__bss: 0x2ded8
   __DATA.__common: 0x2cd0
-  __DATA_DIRTY.__objc_data: 0xa6e8
-  __DATA_DIRTY.__data: 0x1f20
+  __DATA_DIRTY.__objc_data: 0xa738
+  __DATA_DIRTY.__data: 0x1f10
   __DATA_DIRTY.__bss: 0x2548
   __DATA_DIRTY.__common: 0x20
   - /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 40935
-  Symbols:   40769
-  CStrings:  11965
+  Functions: 41043
+  Symbols:   40929
+  CStrings:  11966
 
Symbols:
+ +[WFRemotelyCompletedAction supportsSecureCoding]
+ +[WFVolumeFileLocation locationWithSerializedRepresentation:]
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
+ GCC_except_table10138
+ GCC_except_table10154
+ GCC_except_table10188
+ GCC_except_table10393
+ GCC_except_table10420
+ GCC_except_table10433
+ GCC_except_table10488
+ GCC_except_table10631
+ GCC_except_table10721
+ GCC_except_table10727
+ GCC_except_table10730
+ GCC_except_table10733
+ GCC_except_table10736
+ GCC_except_table10739
+ GCC_except_table10742
+ GCC_except_table10745
+ GCC_except_table10749
+ GCC_except_table10758
+ GCC_except_table10765
+ GCC_except_table10770
+ GCC_except_table10773
+ GCC_except_table10776
+ GCC_except_table10779
+ GCC_except_table10782
+ GCC_except_table10785
+ GCC_except_table10788
+ GCC_except_table10791
+ GCC_except_table10794
+ GCC_except_table10797
+ GCC_except_table10800
+ GCC_except_table10905
+ GCC_except_table11045
+ GCC_except_table11061
+ GCC_except_table11207
+ GCC_except_table11222
+ GCC_except_table11228
+ GCC_except_table11230
+ GCC_except_table11235
+ GCC_except_table11266
+ GCC_except_table11279
+ GCC_except_table11286
+ GCC_except_table11340
+ GCC_except_table11377
+ GCC_except_table11391
+ GCC_except_table11395
+ GCC_except_table11397
+ GCC_except_table11496
+ GCC_except_table11512
+ GCC_except_table11610
+ GCC_except_table11663
+ GCC_except_table11715
+ GCC_except_table11744
+ GCC_except_table1178
+ GCC_except_table11799
+ GCC_except_table11810
+ GCC_except_table11860
+ GCC_except_table11862
+ GCC_except_table11877
+ GCC_except_table12093
+ GCC_except_table12189
+ GCC_except_table12319
+ GCC_except_table12324
+ GCC_except_table12339
+ GCC_except_table12346
+ GCC_except_table12347
+ GCC_except_table12348
+ GCC_except_table12357
+ GCC_except_table12368
+ GCC_except_table12534
+ GCC_except_table12557
+ GCC_except_table12560
+ GCC_except_table12562
+ GCC_except_table1257
+ GCC_except_table12619
+ GCC_except_table12631
+ GCC_except_table12635
+ GCC_except_table12838
+ GCC_except_table12906
+ GCC_except_table13104
+ GCC_except_table13145
+ GCC_except_table13274
+ GCC_except_table13371
+ GCC_except_table13376
+ GCC_except_table13385
+ GCC_except_table13388
+ GCC_except_table1343
+ GCC_except_table13436
+ GCC_except_table13459
+ GCC_except_table13470
+ GCC_except_table13472
+ GCC_except_table1348
+ GCC_except_table13485
+ GCC_except_table13674
+ GCC_except_table13694
+ GCC_except_table13705
+ GCC_except_table13719
+ GCC_except_table13722
+ GCC_except_table13870
+ GCC_except_table13897
+ GCC_except_table13993
+ GCC_except_table1530
+ GCC_except_table1537
+ GCC_except_table1539
+ GCC_except_table1541
+ GCC_except_table1543
+ GCC_except_table1545
+ GCC_except_table1548
+ GCC_except_table1550
+ GCC_except_table1552
+ GCC_except_table1635
+ GCC_except_table1649
+ GCC_except_table1654
+ GCC_except_table1656
+ GCC_except_table1658
+ GCC_except_table1921
+ GCC_except_table2001
+ GCC_except_table2092
+ GCC_except_table2113
+ GCC_except_table2117
+ GCC_except_table2327
+ GCC_except_table2421
+ GCC_except_table2540
+ GCC_except_table2568
+ GCC_except_table2642
+ GCC_except_table2683
+ GCC_except_table2790
+ GCC_except_table2793
+ GCC_except_table2807
+ GCC_except_table2872
+ GCC_except_table2899
+ GCC_except_table2916
+ GCC_except_table2922
+ GCC_except_table3115
+ GCC_except_table3155
+ GCC_except_table3160
+ GCC_except_table3192
+ GCC_except_table3208
+ GCC_except_table3212
+ GCC_except_table3272
+ GCC_except_table3283
+ GCC_except_table3285
+ GCC_except_table3288
+ GCC_except_table3398
+ GCC_except_table3404
+ GCC_except_table3408
+ GCC_except_table3409
+ GCC_except_table3550
+ GCC_except_table3675
+ GCC_except_table3679
+ GCC_except_table4054
+ GCC_except_table4055
+ GCC_except_table4167
+ GCC_except_table4240
+ GCC_except_table4253
+ GCC_except_table4272
+ GCC_except_table4280
+ GCC_except_table4429
+ GCC_except_table4573
+ GCC_except_table4579
+ GCC_except_table4629
+ GCC_except_table4643
+ GCC_except_table4701
+ GCC_except_table4772
+ GCC_except_table4799
+ GCC_except_table4803
+ GCC_except_table4906
+ GCC_except_table4914
+ GCC_except_table4936
+ GCC_except_table4978
+ GCC_except_table5032
+ GCC_except_table5040
+ GCC_except_table5042
+ GCC_except_table5080
+ GCC_except_table5089
+ GCC_except_table5090
+ GCC_except_table5157
+ GCC_except_table5481
+ GCC_except_table5620
+ GCC_except_table5653
+ GCC_except_table5727
+ GCC_except_table5739
+ GCC_except_table5852
+ GCC_except_table5936
+ GCC_except_table6100
+ GCC_except_table6150
+ GCC_except_table6171
+ GCC_except_table6536
+ GCC_except_table6549
+ GCC_except_table6569
+ GCC_except_table6570
+ GCC_except_table661
+ GCC_except_table6636
+ GCC_except_table6637
+ GCC_except_table6642
+ GCC_except_table6643
+ GCC_except_table6646
+ GCC_except_table6652
+ GCC_except_table6657
+ GCC_except_table6662
+ GCC_except_table6663
+ GCC_except_table6710
+ GCC_except_table6715
+ GCC_except_table6773
+ GCC_except_table6789
+ GCC_except_table694
+ GCC_except_table697
+ GCC_except_table699
+ GCC_except_table701
+ GCC_except_table7041
+ GCC_except_table705
+ GCC_except_table7051
+ GCC_except_table7125
+ GCC_except_table7130
+ GCC_except_table7410
+ GCC_except_table7411
+ GCC_except_table7451
+ GCC_except_table7554
+ GCC_except_table7698
+ GCC_except_table7703
+ GCC_except_table7714
+ GCC_except_table7827
+ GCC_except_table7834
+ GCC_except_table7845
+ GCC_except_table7902
+ GCC_except_table7913
+ GCC_except_table7915
+ GCC_except_table7917
+ GCC_except_table7918
+ GCC_except_table8410
+ GCC_except_table8447
+ GCC_except_table8513
+ GCC_except_table8579
+ GCC_except_table865
+ GCC_except_table8779
+ GCC_except_table8789
+ GCC_except_table8791
+ GCC_except_table8793
+ GCC_except_table8795
+ GCC_except_table8799
+ GCC_except_table8801
+ GCC_except_table8813
+ GCC_except_table8830
+ GCC_except_table8843
+ GCC_except_table8849
+ GCC_except_table8856
+ GCC_except_table8903
+ GCC_except_table8909
+ GCC_except_table8915
+ GCC_except_table9047
+ GCC_except_table9106
+ GCC_except_table9139
+ GCC_except_table9141
+ GCC_except_table9147
+ GCC_except_table9150
+ GCC_except_table9152
+ GCC_except_table9161
+ GCC_except_table9164
+ GCC_except_table9186
+ GCC_except_table9187
+ GCC_except_table9188
+ GCC_except_table9190
+ GCC_except_table9195
+ GCC_except_table9303
+ GCC_except_table939
+ GCC_except_table9472
+ GCC_except_table9478
+ GCC_except_table948
+ GCC_except_table9497
+ GCC_except_table9661
+ GCC_except_table9696
+ GCC_except_table9762
+ GCC_except_table9769
+ GCC_except_table9771
+ GCC_except_table9773
+ GCC_except_table9821
+ GCC_except_table9826
+ GCC_except_table9866
+ GCC_except_table9869
+ GCC_except_table9872
+ GCC_except_table9875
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
+ __INSTANCE_METHODS_WFVolumePickerParameter
+ __METACLASS_DATA_WFVolumePickerParameter
+ __OBJC_$_CLASS_METHODS_WFActionDefinitionRegistry(WorkflowKit|WorkflowKit1|WorkflowKit2|WorkflowKit3|WorkflowKit4|WorkflowKit5|WorkflowKit6|WorkflowKit7|WorkflowKit8|WorkflowKit9|WorkflowKit10|WorkflowKit11|WorkflowKit12|WorkflowKit13|WorkflowKit14|WorkflowKit15|WorkflowKit16|WorkflowKit17|WorkflowKit18|WorkflowKit19|WorkflowKit20|WorkflowKit21|WorkflowKit22|WorkflowKit23|WorkflowKit24|WorkflowKit25|WorkflowKit26|WorkflowKit27|WorkflowKit28|WorkflowKit29|WorkflowKit30|WorkflowKit31|WorkflowKit32|WorkflowKit33|WorkflowKit34|WorkflowKit35|WorkflowKit36|WorkflowKit37|WorkflowKit38|WorkflowKit39|WorkflowKit40|WorkflowKit41|WorkflowKit42|WorkflowKit43|WorkflowKit44|WorkflowKit45|WorkflowKit46|WorkflowKit47|WorkflowKit48|WorkflowKit49|WorkflowKit50|WorkflowKit51|WorkflowKit52|WorkflowKit53|WorkflowKit54|WorkflowKit55|WorkflowKit56|WorkflowKit57|WorkflowKit58|WorkflowKit59|WorkflowKit60|WorkflowKit61|WorkflowKit62|WorkflowKit63|WorkflowKit64|WorkflowKit65|WorkflowKit66)
+ __OBJC_$_CLASS_METHODS_WFEnumerationParameter(WorkflowKit|WFParameterPicker)
+ __OBJC_$_CLASS_METHODS_WFRemotelyCompletedAction
+ __OBJC_$_CLASS_METHODS_WFVolumeFileLocation
+ __OBJC_$_CLASS_PROP_LIST_WFRemotelyCompletedAction
+ __OBJC_$_INSTANCE_METHODS_WFEnumerationParameter(WorkflowKit|WFParameterPicker)
+ __OBJC_$_INSTANCE_METHODS_WFRemotelyCompletedAction
+ __OBJC_$_INSTANCE_METHODS_WFSetSilentModeAction
+ __OBJC_$_INSTANCE_METHODS_WFVolumeFileLocation
+ __OBJC_$_INSTANCE_VARIABLES_WFRemotelyCompletedAction
+ __OBJC_$_INSTANCE_VARIABLES_WFVolumeFileLocation
+ __OBJC_$_PROP_LIST_WFRemotelyCompletedAction
+ __OBJC_$_PROP_LIST_WFVariableDataSource
+ __OBJC_$_PROP_LIST_WFVolumeFileLocation
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_WFRemoteExecutionAlertHandling
+ __OBJC_$_PROTOCOL_METHOD_TYPES_WFRemoteExecutionAlertHandling
+ __OBJC_$_PROTOCOL_REFS_WFRemoteExecutionAlertHandling
+ __OBJC_CLASS_PROTOCOLS_$_WFEnumerationParameter(WorkflowKit|WFParameterPicker)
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
+ __PROPERTIES_WFVolumePickerParameter
+ ___103+[WFWorkflowReference watchClockAppBundleIdentifierForAssociatedAppBundleIdentifier:actionIdentifiers:]_block_invoke
+ ___118-[WFBackgroundShortcutRunner workflowController:handleUnsupportedEnvironmentForAction:currentState:completionHandler:]_block_invoke
+ ___87-[WFBackgroundShortcutRunner presentAlertForRemotelyCompletedAction:completionHandler:]_block_invoke
+ ___WFRemoteExecuteActionIfApplicableReportingAcknowledgedAlert_block_invoke
+ ___block_descriptor_40_e8_32bs_e53_v32?0"WFContentCollection"8"WFAlert"16"NSError"24ls32l8
+ ___block_descriptor_40_e8_32s_e20_24?0"LNValue"8Q16ls32l8
+ ___block_descriptor_56_e8_32s40s48bs_e57_v24?0"WFRemoteExecutionRunRequestResponse"8"NSError"16ls32l8s48l8s40l8
+ ___block_descriptor_64_e8_32s40s48bs_e53_v32?0"WFContentCollection"8"WFAlert"16"NSError"24ls32l8s40l8s48l8
+ _flat unique So21WFWorkflowReferencing_p
+ _objc_msgSend$acknowledgedAlert
+ _objc_msgSend$actionIndex
+ _objc_msgSend$alertButtonTitle
+ _objc_msgSend$alertMessage
+ _objc_msgSend$alertTitle
+ _objc_msgSend$bundleIdentifierOfSystemShortcutEntryWithToken:error:
+ _objc_msgSend$configuredSystemActionForSystemShortcutWithToken:bundleIdentifier:error:
+ _objc_msgSend$dispositionForRemoteExecutionAlert:
+ _objc_msgSend$editingContext
+ _objc_msgSend$editingWorkflowID
+ _objc_msgSend$firingTriggerIdentifier
+ _objc_msgSend$initWithActionIndex:output:alertTitle:alertMessage:alertButtonTitle:
+ _objc_msgSend$initWithKey:table:locale:bundleURL:
+ _objc_msgSend$initWithURL:fileLocation:workflowID:
+ _objc_msgSend$initWithVolumeUUID:volumeName:relativeSubpath:
+ _objc_msgSend$isActionRegionallyHidden:
+ _objc_msgSend$joinsMultipleValuesWithDisjunction
+ _objc_msgSend$localizedDisjunctiveListOfStrings:
+ _objc_msgSend$moveSystemShortcutEntryWithToken:toBundleIdentifier:configuredSystemAction:error:
+ _objc_msgSend$okButtonWithHandler:preferred:
+ _objc_msgSend$presentAlertForRemotelyCompletedAction:completionHandler:
+ _objc_msgSend$regionallyHiddenActionIdentifiers
+ _objc_msgSend$remotelyCompletedAction
+ _objc_msgSend$setAcknowledgedAlert:
+ _objc_msgSend$setRemotelyCompletedAction:
+ _objc_msgSend$volumeName
+ _objc_msgSend$volumeUUID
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
+ _symbolic So21WFFilePickerParameterC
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
+ _symbolic _____Sg 16GenerativeModels0aB12AvailabilityV0C0O15UnavailableInfoV0D6ReasonO
+ _symbolic ______SSt 10Foundation4UUIDV
+ _symbolic ______p So21WFWorkflowReferencingP
+ _symbolic _____m 11WorkflowKit19WFConditionalActionC
+ _symbolic _____y_____SSG s17_NativeDictionaryV 10Foundation4UUIDV
+ _symbolic _____y_____SSG s18_DictionaryStorageC 10Foundation4UUIDV
+ _symbolic _____y______SStG s23_ContiguousArrayStorageC 10Foundation4UUIDV
- GCC_except_table10106
- GCC_except_table10122
- GCC_except_table10156
- GCC_except_table10361
- GCC_except_table10388
- GCC_except_table10401
- GCC_except_table10456
- GCC_except_table10599
- GCC_except_table10680
- GCC_except_table10686
- GCC_except_table10689
- GCC_except_table10692
- GCC_except_table10695
- GCC_except_table10698
- GCC_except_table10701
- GCC_except_table10704
- GCC_except_table10708
- GCC_except_table10712
- GCC_except_table10717
- GCC_except_table10724
- GCC_except_table10729
- GCC_except_table10732
- GCC_except_table10735
- GCC_except_table10738
- GCC_except_table10741
- GCC_except_table10744
- GCC_except_table10747
- GCC_except_table10750
- GCC_except_table10756
- GCC_except_table10759
- GCC_except_table10864
- GCC_except_table11004
- GCC_except_table11020
- GCC_except_table11166
- GCC_except_table11181
- GCC_except_table11187
- GCC_except_table11189
- GCC_except_table11194
- GCC_except_table11225
- GCC_except_table11238
- GCC_except_table11245
- GCC_except_table11299
- GCC_except_table11336
- GCC_except_table11350
- GCC_except_table11354
- GCC_except_table11356
- GCC_except_table11455
- GCC_except_table11471
- GCC_except_table11569
- GCC_except_table11622
- GCC_except_table11674
- GCC_except_table11703
- GCC_except_table11758
- GCC_except_table11769
- GCC_except_table1177
- GCC_except_table11819
- GCC_except_table11821
- GCC_except_table11836
- GCC_except_table12052
- GCC_except_table12148
- GCC_except_table12183
- GCC_except_table12278
- GCC_except_table12283
- GCC_except_table12298
- GCC_except_table12305
- GCC_except_table12307
- GCC_except_table12316
- GCC_except_table12327
- GCC_except_table12480
- GCC_except_table12503
- GCC_except_table12506
- GCC_except_table12508
- GCC_except_table1256
- GCC_except_table12565
- GCC_except_table12577
- GCC_except_table12581
- GCC_except_table12784
- GCC_except_table12852
- GCC_except_table13050
- GCC_except_table13091
- GCC_except_table13220
- GCC_except_table13317
- GCC_except_table13322
- GCC_except_table13331
- GCC_except_table13334
- GCC_except_table13382
- GCC_except_table13405
- GCC_except_table13416
- GCC_except_table13418
- GCC_except_table1342
- GCC_except_table13431
- GCC_except_table1347
- GCC_except_table13620
- GCC_except_table13640
- GCC_except_table13651
- GCC_except_table13665
- GCC_except_table13668
- GCC_except_table13816
- GCC_except_table13843
- GCC_except_table13939
- GCC_except_table1529
- GCC_except_table1536
- GCC_except_table1538
- GCC_except_table1540
- GCC_except_table1542
- GCC_except_table1544
- GCC_except_table1547
- GCC_except_table1549
- GCC_except_table1551
- GCC_except_table1634
- GCC_except_table1648
- GCC_except_table1653
- GCC_except_table1655
- GCC_except_table1657
- GCC_except_table1918
- GCC_except_table1994
- GCC_except_table2085
- GCC_except_table2106
- GCC_except_table2110
- GCC_except_table2320
- GCC_except_table2414
- GCC_except_table2533
- GCC_except_table2561
- GCC_except_table2635
- GCC_except_table2676
- GCC_except_table2783
- GCC_except_table2786
- GCC_except_table2800
- GCC_except_table2865
- GCC_except_table2892
- GCC_except_table2909
- GCC_except_table2915
- GCC_except_table3108
- GCC_except_table3148
- GCC_except_table3153
- GCC_except_table3185
- GCC_except_table3201
- GCC_except_table3205
- GCC_except_table3265
- GCC_except_table3276
- GCC_except_table3278
- GCC_except_table3281
- GCC_except_table3391
- GCC_except_table3395
- GCC_except_table3397
- GCC_except_table3401
- GCC_except_table3540
- GCC_except_table3663
- GCC_except_table3667
- GCC_except_table4043
- GCC_except_table4044
- GCC_except_table4155
- GCC_except_table4228
- GCC_except_table4241
- GCC_except_table4260
- GCC_except_table4268
- GCC_except_table4417
- GCC_except_table4555
- GCC_except_table4561
- GCC_except_table4617
- GCC_except_table4631
- GCC_except_table4689
- GCC_except_table4760
- GCC_except_table4787
- GCC_except_table4791
- GCC_except_table4894
- GCC_except_table4902
- GCC_except_table4924
- GCC_except_table4964
- GCC_except_table5018
- GCC_except_table5026
- GCC_except_table5028
- GCC_except_table5066
- GCC_except_table5075
- GCC_except_table5076
- GCC_except_table5143
- GCC_except_table5467
- GCC_except_table5606
- GCC_except_table5639
- GCC_except_table5713
- GCC_except_table5725
- GCC_except_table5838
- GCC_except_table5922
- GCC_except_table6086
- GCC_except_table6136
- GCC_except_table6157
- GCC_except_table6508
- GCC_except_table6521
- GCC_except_table6541
- GCC_except_table6542
- GCC_except_table660
- GCC_except_table6604
- GCC_except_table6605
- GCC_except_table6610
- GCC_except_table6611
- GCC_except_table6614
- GCC_except_table6620
- GCC_except_table6625
- GCC_except_table6630
- GCC_except_table6631
- GCC_except_table6678
- GCC_except_table6683
- GCC_except_table6741
- GCC_except_table6757
- GCC_except_table693
- GCC_except_table696
- GCC_except_table698
- GCC_except_table700
- GCC_except_table7009
- GCC_except_table7019
- GCC_except_table704
- GCC_except_table7093
- GCC_except_table7098
- GCC_except_table7378
- GCC_except_table7379
- GCC_except_table7419
- GCC_except_table7522
- GCC_except_table7666
- GCC_except_table7671
- GCC_except_table7682
- GCC_except_table7795
- GCC_except_table7802
- GCC_except_table7813
- GCC_except_table7870
- GCC_except_table7881
- GCC_except_table7883
- GCC_except_table7885
- GCC_except_table7886
- GCC_except_table8378
- GCC_except_table8415
- GCC_except_table8481
- GCC_except_table8547
- GCC_except_table864
- GCC_except_table8747
- GCC_except_table8753
- GCC_except_table8757
- GCC_except_table8759
- GCC_except_table8761
- GCC_except_table8763
- GCC_except_table8767
- GCC_except_table8769
- GCC_except_table8781
- GCC_except_table8798
- GCC_except_table8811
- GCC_except_table8824
- GCC_except_table8871
- GCC_except_table8877
- GCC_except_table8883
- GCC_except_table9015
- GCC_except_table9074
- GCC_except_table9107
- GCC_except_table9109
- GCC_except_table9115
- GCC_except_table9118
- GCC_except_table9120
- GCC_except_table9122
- GCC_except_table9129
- GCC_except_table9132
- GCC_except_table9155
- GCC_except_table9156
- GCC_except_table9158
- GCC_except_table9163
- GCC_except_table9271
- GCC_except_table938
- GCC_except_table9440
- GCC_except_table9446
- GCC_except_table9465
- GCC_except_table947
- GCC_except_table9629
- GCC_except_table9664
- GCC_except_table9730
- GCC_except_table9737
- GCC_except_table9739
- GCC_except_table9741
- GCC_except_table9789
- GCC_except_table9794
- GCC_except_table9834
- GCC_except_table9837
- GCC_except_table9840
- GCC_except_table9843
- _WFAppleIntelligenceActionIsHiddenForRegion
- __OBJC_$_CLASS_METHODS_WFActionDefinitionRegistry(WorkflowKit|WorkflowKit1|WorkflowKit2|WorkflowKit3|WorkflowKit4|WorkflowKit5|WorkflowKit6|WorkflowKit7|WorkflowKit8|WorkflowKit9|WorkflowKit10|WorkflowKit11|WorkflowKit12|WorkflowKit13|WorkflowKit14|WorkflowKit15|WorkflowKit16|WorkflowKit17|WorkflowKit18|WorkflowKit19|WorkflowKit20|WorkflowKit21|WorkflowKit22|WorkflowKit23|WorkflowKit24|WorkflowKit25|WorkflowKit26|WorkflowKit27|WorkflowKit28|WorkflowKit29|WorkflowKit30|WorkflowKit31|WorkflowKit32|WorkflowKit33|WorkflowKit34|WorkflowKit35|WorkflowKit36|WorkflowKit37|WorkflowKit38|WorkflowKit39|WorkflowKit40|WorkflowKit41|WorkflowKit42|WorkflowKit43|WorkflowKit44|WorkflowKit45|WorkflowKit46|WorkflowKit47|WorkflowKit48|WorkflowKit49|WorkflowKit50|WorkflowKit51|WorkflowKit52|WorkflowKit53|WorkflowKit54|WorkflowKit55|WorkflowKit56|WorkflowKit57|WorkflowKit58|WorkflowKit59|WorkflowKit60|WorkflowKit61|WorkflowKit62|WorkflowKit63|WorkflowKit64|WorkflowKit65|WorkflowKit66|WorkflowKit67|WorkflowKit68)
- __OBJC_$_INSTANCE_METHODS_WFEnumerationParameter(WFParameterPicker)
- __OBJC_CLASS_PROTOCOLS_$_WFEnumerationParameter(WFParameterPicker)
- ___block_descriptor_40_e8_32s_e40_"<WFParameterState>"24?0"LNValue"8Q16ls32l8
- ___block_descriptor_48_e8_32s40bs_e57_v24?0"WFRemoteExecutionRunRequestResponse"8"NSError"16ls32l8s40l8
- _objc_msgSend$isActionHiddenDueToRegionalPolicy
- _symbolic Shy_____G 10Foundation4UUIDV
- _symbolic Shy_____GIegr_ 16GenerativeModels0aB12AvailabilityV0C0O15UnavailableInfoV0D6ReasonO
- _symbolic Shy_____G______pIgrzo_ 10Foundation4UUIDV s5ErrorP
- _symbolic _____ 16GenerativeModels0aB12AvailabilityV0C0O15UnavailableInfoV
- _symbolic _____y_____G s11_SetStorageC 10Foundation4UUIDV
CStrings:
+ "#"
+ "%s Acknowledging alert (%{public}@) without presenting it, the user interface will show it later"
+ "%s Failed to load possible states for parameter: %@ with error: %@"
+ "%s ToolKit client dropped a dialog request of type %{public}@ without implementing a ToolDialogHandler"
+ "%s Unable to present alert (%{public}@), cancelling it and failing the run request"
+ "%{public}@ already finished remotely, showing its result instead of running it again"
+ "%{public}@ finished remotely with an alert that can't be shown here, handing off"
+ "-[WFDialogTransformer handleUIRequestResponse:error:forRequest:shouldFailoverToLocalUI:completionHandler:]"
+ "<%@: %p, volumeUUID: %@, volumeName: %@, relativeSubpath: %@>"
+ "EnhancedSiri is disabled and the legacy partner is not offerable, not showing v2 entry for legacy partner"
+ "EnhancedSiri is disabled and the legacy partner is offerable, showing v2 entry for legacy partner"
+ "Failed to move a System Shortcut Entry to %{public}s: %@"
+ "Fetch System Shortcut bundle identifier"
+ "Fetch all System Shortcut bundle identifiers"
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
+ "volumeUUID"
- "@\"<WFParameterState>\"24@?0@\"LNValue\"8Q16"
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
