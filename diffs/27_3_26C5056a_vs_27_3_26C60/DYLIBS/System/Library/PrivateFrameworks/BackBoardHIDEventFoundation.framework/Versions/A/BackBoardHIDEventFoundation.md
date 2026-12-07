## BackBoardHIDEventFoundation

> `/System/Library/PrivateFrameworks/BackBoardHIDEventFoundation.framework/Versions/A/BackBoardHIDEventFoundation`

```diff

 877.3.9.0.0
-  __TEXT.__text: 0x44128
+  __TEXT.__text: 0x44984
   __TEXT.__objc_methlist: 0x23d0
   __TEXT.__const: 0x68c
   __TEXT.__constg_swiftt: 0x1b0

   __TEXT.__swift5_reflstr: 0x12c
   __TEXT.__swift5_fieldmd: 0x1bc
   __TEXT.__swift5_builtin: 0x28
-  __TEXT.__cstring: 0x347f
+  __TEXT.__cstring: 0x34a2
   __TEXT.__swift5_types: 0x24
   __TEXT.__swift5_proto: 0x24
   __TEXT.__swift5_mpenum: 0x8
   __TEXT.__swift5_assocty: 0x18
-  __TEXT.__gcc_except_tab: 0x570
-  __TEXT.__oslogstring: 0x3550
-  __TEXT.__unwind_info: 0xfd0
+  __TEXT.__gcc_except_tab: 0x568
+  __TEXT.__oslogstring: 0x3615
+  __TEXT.__unwind_info: 0xfd8
   __TEXT.__eh_frame: 0x158
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x728
+  __DATA_CONST.__const: 0x748
   __DATA_CONST.__objc_classlist: 0x1c0
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x108

   __DATA_CONST.__objc_superrefs: 0x120
   __DATA_CONST.__objc_arraydata: 0x290
   __DATA_CONST.__got: 0x438
-  __AUTH_CONST.__const: 0x1e78
+  __AUTH_CONST.__const: 0x1e58
   __AUTH_CONST.__cfstring: 0x2be0
   __AUTH_CONST.__objc_const: 0x62e8
   __AUTH_CONST.__objc_intobj: 0x3d8

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 1159
-  Symbols:   2947
-  CStrings:  709
+  Functions: 1162
+  Symbols:   2951
+  CStrings:  712
 
Symbols:
+ -[BKEventDeferringEnvironmentGraph _constraintSourcePIDsForPredicateTarget:]
+ -[BKEventDeferringEnvironmentGraph _constraintsForPredicateTarget:selectionPath:]
+ GCC_except_table276
+ GCC_except_table316
+ GCC_except_table373
+ GCC_except_table433
+ GCC_except_table446
+ GCC_except_table451
+ GCC_except_table458
+ GCC_except_table461
+ GCC_except_table496
+ GCC_except_table500
+ GCC_except_table727
+ GCC_except_table730
+ GCC_except_table767
+ GCC_except_table814
+ GCC_except_table876
+ GCC_except_table892
+ GCC_except_table926
+ ___block_descriptor_36_e34_B16?0"BKSHIDEventDeferringRule"8l
+ ___block_descriptor_36_e47_B16?0"BKSHIDEventDeferringModalityAssertion"8l
+ _objc_msgSend$_assertion:isFromSourcePIDs:
- GCC_except_table275
- GCC_except_table315
- GCC_except_table372
- GCC_except_table432
- GCC_except_table445
- GCC_except_table450
- GCC_except_table457
- GCC_except_table460
- GCC_except_table495
- GCC_except_table499
- GCC_except_table726
- GCC_except_table729
- GCC_except_table766
- GCC_except_table813
- GCC_except_table875
- GCC_except_table891
- GCC_except_table923
- ___block_descriptor_32_e47_B16?0"BKSHIDEventDeferringModalityAssertion"8l
Functions:
~ -[BKEventDeferringRuleNode sourceTarget] : 172 -> 144
~ -[BKHIDEventDeliveryManager _lock_setDeferringRules:forClientWithPID:] : 220 -> 324
~ -[BKHIDEventDeliveryManager setModalityAssertions:forClientWithPID:] : 184 -> 260
~ ___68-[BKHIDEventDeliveryManager setModalityAssertions:forClientWithPID:]_block_invoke : 552 -> 732
~ -[BKHIDEventDeliveryManager _deferringTargetsForChainPath:] : 652 -> 624
~ ___70-[BKHIDEventDeliveryManager _lock_setDeferringRules:forClientWithPID:]_block_invoke : 672 -> 244
+ ___70-[BKHIDEventDeliveryManager _lock_setDeferringRules:forClientWithPID:]_block_invoke.292
~ ___66-[BKEventDeferringGraph requestSelectionChanges:forClientWithPID:]_block_invoke : 3604 -> 3532
~ -[BKEventDeferringEnvironmentGraph deferringPathForPID:dispatchTarget:returnModalities:returnConstraints:] : 1380 -> 1384
~ -[BKEventDeferringEnvironmentGraph _choosePredicateNodeFromSet:forSelectionPath:] : 1156 -> 1164
~ ___94-[BKEventDeferringEnvironmentGraph _applyConstraintDrivenSelectionForPID:previousConstraints:]_block_invoke.43 : 4420 -> 4432
~ -[BKEventDeferringEnvironmentGraph _latestConstrainedSiblingTargetForTarget:siblingTargets:siblingNodes:predicateTargets:selectionPath:] : 904 -> 1528
~ ___78-[BKEventDeferringEnvironmentGraph _revalidateSelectionAfterRuleChangeForPID:]_block_invoke_2 : 1724 -> 1736
~ -[BKEventDeferringEnvironmentGraph _nodeIsReachableFromSupernode:selectionPath:] : 1740 -> 1732
+ -[BKEventDeferringEnvironmentGraph _constraintsForPredicateTarget:selectionPath:]
~ -[BKEventDeferringEnvironmentGraph _derivedPathForTreeContainingNode:selectionPath:] : 388 -> 392
+ -[BKEventDeferringEnvironmentGraph _constraintSourcePIDsForPredicateTarget:]
CStrings:
+ "B16@?0@\"BKSHIDEventDeferringRule\"8"
+ "constraint %{public}@ ignored: not from pids %{public}@"
+ "latestConstrainedSiblingTargetForTarget: ignoring constraint %{public}@ on %{public}@: not from pids %{public}@"
+ "latestConstrainedSiblingTargetForTarget:%{public}@ (filtered) returning %{public}@"
+ "setDeferringRules: dropping rule with identity pid:%d from pid:%d: %{public}@"
+ "setModalityAssertions: target not owned by submitting pid(%d): %{public}@"
- "  sibling=%{public}@ constraints=%{public}@"
- "latestConstrainedSiblingTargetForTarget: returning %{public}@"
- "latestConstrainedSiblingTargetForTarget: targetTarget=%{public}@ siblings=%{public}@ map=%{public}@"
```
