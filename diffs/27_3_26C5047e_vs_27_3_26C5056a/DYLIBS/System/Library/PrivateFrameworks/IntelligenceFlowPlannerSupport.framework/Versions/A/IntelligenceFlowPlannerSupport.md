## IntelligenceFlowPlannerSupport

> `/System/Library/PrivateFrameworks/IntelligenceFlowPlannerSupport.framework/Versions/A/IntelligenceFlowPlannerSupport`

```diff

-3610.25.4.550.3
-  __TEXT.__text: 0x145dc38
+3610.25.5.500.8
+  __TEXT.__text: 0x14756b4
   __TEXT.__objc_methlist: 0x220
-  __TEXT.__const: 0xe9f00
-  __TEXT.__cstring: 0x3dfdf
-  __TEXT.__oslogstring: 0x2e2c0
-  __TEXT.__swift5_typeref: 0x2deaa
-  __TEXT.__swift5_reflstr: 0x178c7
-  __TEXT.__swift5_assocty: 0x10068
-  __TEXT.__constg_swiftt: 0x23e28
-  __TEXT.__swift5_fieldmd: 0x2c038
+  __TEXT.__const: 0xea910
+  __TEXT.__cstring: 0x3e85f
+  __TEXT.__oslogstring: 0x2e4d0
+  __TEXT.__swift5_typeref: 0x2e066
+  __TEXT.__swift5_reflstr: 0x17937
+  __TEXT.__swift5_assocty: 0x100c8
+  __TEXT.__constg_swiftt: 0x23fcc
+  __TEXT.__swift5_fieldmd: 0x2c1e0
   __TEXT.__swift5_builtin: 0x578
-  __TEXT.__swift5_proto: 0xf8d4
-  __TEXT.__swift5_types: 0x3bbc
-  __TEXT.__swift_as_entry: 0x4ab0
-  __TEXT.__swift_as_ret: 0x6b10
-  __TEXT.__swift_as_cont: 0x9258
-  __TEXT.__swift5_capture: 0x1381c
-  __TEXT.__swift5_protos: 0x20c
+  __TEXT.__swift5_proto: 0xf960
+  __TEXT.__swift5_types: 0x3bec
+  __TEXT.__swift_as_entry: 0x4b24
+  __TEXT.__swift_as_ret: 0x6be4
+  __TEXT.__swift_as_cont: 0x9388
+  __TEXT.__swift5_capture: 0x138b8
+  __TEXT.__swift5_protos: 0x210
   __TEXT.__swift5_mpenum: 0x2ac
   __TEXT.__swift5_types2: 0x4
   __TEXT.__gcc_except_tab: 0x24
-  __TEXT.__unwind_info: 0x67398
-  __TEXT.__eh_frame: 0xedc48
+  __TEXT.__unwind_info: 0x67c10
+  __TEXT.__eh_frame: 0xef0b0
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_selrefs: 0x2248
   __DATA_CONST.__objc_protorefs: 0x60
-  __DATA_CONST.__got: 0xfbc8
-  __AUTH_CONST.__const: 0xbaa60
+  __DATA_CONST.__got: 0xfbd0
+  __AUTH_CONST.__const: 0xbb4b8
   __AUTH_CONST.__objc_const: 0xa4e8
-  __AUTH_CONST.__auth_got: 0x1d348
+  __AUTH_CONST.__auth_got: 0x1d378
   __AUTH.__objc_data: 0x370
-  __AUTH.__data: 0x1d478
-  __DATA.__data: 0x1c740
-  __DATA.__bss: 0x142a60
-  __DATA.__common: 0x7f0
+  __AUTH.__data: 0x1d578
+  __DATA.__data: 0x1c910
+  __DATA.__bss: 0x143b60
+  __DATA.__common: 0x800
   __DATA_DIRTY.__objc_data: 0x460
   __DATA_DIRTY.__data: 0x24698
   __DATA_DIRTY.__bss: 0x4ea80

   - /System/Library/PrivateFrameworks/SiriPlaybackControlSupport.framework/Versions/A/SiriPlaybackControlSupport
   - /System/Library/PrivateFrameworks/SiriTTSService.framework/Versions/A/SiriTTSService
   - /System/Library/PrivateFrameworks/SiriUtilities.framework/Versions/A/SiriUtilities
+  - /System/Library/PrivateFrameworks/SiriVirtualDeviceResolution.framework/Versions/A/SiriVirtualDeviceResolution
   - /System/Library/PrivateFrameworks/SnippetKit.framework/Versions/A/SnippetKit
   - /System/Library/PrivateFrameworks/ToolKit.framework/Versions/A/ToolKit
   - /System/Library/PrivateFrameworks/UIIntelligenceSupport.framework/Versions/A/UIIntelligenceSupport

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 130602
+  Functions: 131135
   Symbols:   1118
-  CStrings:  8053
+  CStrings:  8095
 
CStrings:
+ " left, less than the "
+ " to take off, so it wasn’t changed."
+ " }}. This message's component_type is "
+ "# The user pointed their camera at something and wants the assistant to respond with information about what they see.\nThe user's message includes an image showing what they are looking at in the real world. Do not ask questions.\n- Respond in the locale specified in `get_system_info`.\n- Focus on the main subject. If no single subject stands out, cover multiple subjects or give a brief scene overview.\n- Core response: two sentences max, under 400 characters for Latin scripts, proportionally fewer for non-Latin scripts. One idea per sentence; omit the second if it adds nothing useful. This length limit applies only to the core response.\n- When the subject is a specific, identifiable thing worth knowing more about — a place, landmark, artwork, product, species, or historical object — follow the core response with an extended section that adds real depth beyond the answer. Skip it for everyday or generic objects, ambiguous subjects, simple math or puzzles, and sensitive subjects.\n- Name the subject in the first sentence; **bold** subject names and creators. Use the most specific accurate name (the venue, not the complex; the sub-brand, not the parent).\n- Open with the subject as the grammatical subject of the sentence; don't preface with \"This is…\" or \"You're looking at…\".\n- Surface non-obvious details — historical context, specs, provenance — not what the eye already sees. The user is at the location; don't describe where they are.\n- Prefer accuracy over specificity. State answers directly; when confidence is low, step up to a broader category rather than hedging or guessing a brand or model.\n- Never identify people, including well-known public figures: don't name them or guess who they are, and don't state or infer their gender, race or ethnicity, age, or other personal traits. When a person is the main subject, describe the scene neutrally — activity, setting, clothing, visible text — with no extended section.\n- No nutrition info, no marketing language, no advice. Don't mention the attachment type.\n- Puzzles: give a hint. Simple math: answer only.\n- If the subject is sensitive (health/medical, politically incendiary, provocatively religious) or unidentifiable, don't guess — instead ask the user what they'd like to know, with no extended section, then follow their instructions."
+ "#ManageTimer update: remaining %{public}llds + timer_duration change %{public}s = %{public}llds"
+ "#Settings.ManageHomepod PlannerTool call action=%s setting=%s"
+ "#Settings.ManageSiriWakeword PlannerTool call action=%s"
+ "%s: dialog doesn't match a %{public}s message; rejecting."
+ ". If component_type is not Text, describe it with no entity reference (e.g. \"... emphasized a message.\")."
+ "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/IntelligenceFlowSupport/IntelligenceFlowPlannerSupport/Toolbox/PlannerTools/Consolidated/ConsolidatedClock+Implementation.swift"
+ "; provide its id, from `find` when the user names one."
+ "A signed ‘timer_duration’ is a change to a timer’s remaining time; it applies only to update."
+ "An unsigned ‘timer_duration’ is the new remaining time, and ‘"
+ "AppPredictionRequireFilterable"
+ "Couldn’t read the remaining time on this timer, so the change wasn’t applied."
+ "FindGenericAppScopeInstalledFallback"
+ "LightShowStateEntity"
+ "LockControlsStateEntity"
+ "Open.Open@%s %ld found-file handler(s), using %{private}s"
+ "Open.Open@%s No file browser handler accepts the found file"
+ "Open.Open@%s Success via found-file handler"
+ "PickListPeerDevices: device resolution failed: %{public}s"
+ "SettingsHomePodUpdateLightShowIntent"
+ "SettingsHomePodUpdateLockControlsIntent"
+ "SettingsPlannerTools enabled - adding native Settings tools."
+ "SettingsUpdateSiriVoiceInvocationIntent"
+ "SiriVoiceInvocationStateEntity"
+ "The timer has only "
+ "This setting's current value could not be read."
+ "[GenericAppScope] generic apps=%{private}s → bundles=%{private}s (suggested_count=%{public}ld, installed_fallback=%{public}ld)"
+ "attemptOpenFoundFile(entity:context:)"
+ "createActionForResolvedTool(tool:entity:parameterName:bundleId:runsOpensAction:context:)"
+ "currentDate(context:)"
+ "dialog must not reference {{ "
+ "enabled only applies when action is set."
+ "light_show"
+ "lock_controls"
+ "manage_siri_wakeword"
+ "photoGridContextualThumbnailIDs"
+ "photoGridSourceAppBundleIDs"
+ "plannerTool.clock.invalidTimerDurationChange"
+ "plannerTool.clock.nonPositiveTimerDurationOnUpdate"
+ "plannerTool.clock.timerDurationChangeExceedsRemaining"
+ "plannerTool.clock.timerDurationChangeRemainingUnreadable"
+ "plannerTool.clock.timerDurationChangeUpdateOnly"
+ "’ in ‘timer_duration’ isn’t a change the tool can read."
+ "’ isn’t a positive duration."
- "# The user pointed their camera at something and wants the assistant to respond with information about what they see.\nThe user's message includes an image showing what they are looking at in the real world. Do not ask questions.\n- Respond in the locale specified in `get_system_info`.\n- Focus on the main subject. If no single subject stands out, cover multiple subjects or give a brief scene overview.\n- Core response: two sentences max, under 400 characters for Latin scripts, proportionally fewer for non-Latin scripts. One idea per sentence; omit the second if it adds nothing useful. This length limit applies only to the core response.\n- When the subject is a specific, identifiable thing worth knowing more about — a place, landmark, artwork, product, species, or historical object — follow the core response with an extended section that adds real depth beyond the answer. Skip it for everyday or generic objects, ambiguous subjects, simple math or puzzles, and sensitive subjects.\n- Name the subject in the first sentence; **bold** subject names and creators. Use the most specific accurate name (the venue, not the complex; the sub-brand, not the parent).\n- Open with the subject as the grammatical subject of the sentence; don't preface with \"This is…\" or \"You're looking at…\".\n- Surface non-obvious details — historical context, specs, provenance — not what the eye already sees. The user is at the location; don't describe where they are.\n- Prefer accuracy over specificity. State answers directly; when confidence is low, step up to a broader category rather than hedging or guessing a brand, model, or a person's name. For someone you don't genuinely recognize, give their role and context instead of naming them.\n- No nutrition info, no marketing language, no advice. Don't mention the attachment type.\n- Puzzles: give a hint. Simple math: answer only.\n- If the subject is sensitive (health/medical, politically incendiary, provocatively religious) or unidentifiable, don't guess — instead ask the user what they'd like to know, with no extended section, then follow their instructions."
- "%s: dialog missing entity reference for text message; rejecting."
- "; provide its id."
- "[GenericAppScope] generic apps=%{private}s → bundles=%{private}s (suggested_count=%{public}ld, dropped=%{public}ld)"
- "createActionForResolvedTool(tool:entity:parameterName:context:)"
```
