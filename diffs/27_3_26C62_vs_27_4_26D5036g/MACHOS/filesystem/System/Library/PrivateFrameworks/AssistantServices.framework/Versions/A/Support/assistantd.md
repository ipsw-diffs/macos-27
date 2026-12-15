## assistantd

> `/System/Library/PrivateFrameworks/AssistantServices.framework/Versions/A/Support/assistantd`

### Sections with Same Size but Changed Content

- `__TEXT.__eh_frame`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__auth_got`
- `__DATA.__data`

```diff

-3610.19.4.14.1
-  __TEXT.__text: 0x566b80
+3615.1.3.0.0
+  __TEXT.__text: 0x568910
   __TEXT.__auth_stubs: 0x34f0
-  __TEXT.__objc_stubs: 0x46d40
-  __TEXT.__objc_methlist: 0x2345c
-  __TEXT.__cstring: 0x50444
+  __TEXT.__objc_stubs: 0x46ec0
+  __TEXT.__objc_methlist: 0x23514
+  __TEXT.__cstring: 0x50b68
   __TEXT.__const: 0xa2f78
   __TEXT.__dlopen_cstrs: 0x4e2
-  __TEXT.__gcc_except_tab: 0x494c
-  __TEXT.__oslogstring: 0x497cc
-  __TEXT.__objc_classname: 0x4ec1
-  __TEXT.__objc_methname: 0x625a0
-  __TEXT.__objc_methtype: 0xf300
-  __TEXT.__ustring: 0xb6
-  __TEXT.__unwind_info: 0xcff8
+  __TEXT.__gcc_except_tab: 0x4990
+  __TEXT.__oslogstring: 0x49af4
+  __TEXT.__objc_classname: 0x4ef8
+  __TEXT.__objc_methname: 0x628be
+  __TEXT.__objc_methtype: 0xf32a
+  __TEXT.__ustring: 0x1de
+  __TEXT.__unwind_info: 0xd058
   __TEXT.__eh_frame: 0x140
-  __DATA_CONST.__const: 0x246d0
-  __DATA_CONST.__cfstring: 0x126e0
-  __DATA_CONST.__objc_classlist: 0xcf0
+  __DATA_CONST.__const: 0x24810
+  __DATA_CONST.__cfstring: 0x12a40
+  __DATA_CONST.__objc_classlist: 0xd00
   __DATA_CONST.__objc_catlist: 0x638
   __DATA_CONST.__objc_protolist: 0x6a8
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0xb0
-  __DATA_CONST.__objc_superrefs: 0xac0
-  __DATA_CONST.__objc_arraydata: 0x4c0
+  __DATA_CONST.__objc_superrefs: 0xac8
+  __DATA_CONST.__objc_arraydata: 0x590
   __DATA_CONST.__objc_arrayobj: 0x1b0
   __DATA_CONST.__objc_intobj: 0x798
-  __DATA_CONST.__objc_dictobj: 0x2f8
+  __DATA_CONST.__objc_dictobj: 0x320
   __DATA_CONST.__objc_doubleobj: 0x20
   __DATA_CONST.__objc_floatobj: 0x30
   __DATA_CONST.__auth_got: 0x1a88
-  __DATA_CONST.__got: 0x3b28
+  __DATA_CONST.__got: 0x3b30
   __DATA_CONST.__auth_ptr: 0x20
-  __DATA.__objc_const: 0x33db0
-  __DATA.__objc_selrefs: 0x15110
-  __DATA.__objc_ivar: 0x271c
-  __DATA.__objc_data: 0x8160
+  __DATA.__objc_const: 0x34048
+  __DATA.__objc_selrefs: 0x15178
+  __DATA.__objc_ivar: 0x2744
+  __DATA.__objc_data: 0x8200
   __DATA.__data: 0x5b50
-  __DATA.__bss: 0xac8
+  __DATA.__bss: 0xad8
   __DATA.__common: 0x1428
   - /System/Library/Frameworks/AVFoundation.framework/Versions/A/AVFoundation
   - /System/Library/Frameworks/AVRouting.framework/Versions/A/AVRouting

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libresolv.9.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 14766
+  Functions: 14794
   Symbols:   2848
-  CStrings:  27554
+  CStrings:  27628
 
CStrings:
+ "%s #IFToolbox no readiness answer for %{public}@ within %.1fs of creating the provider; reporting the toolbox as not ready"
+ "%s #IFToolbox readiness not reported yet for %{public}@; asset status carries the pending marker"
+ "%s #SiriAvailability toolbox readiness not reported yet for %{public}@; %{public}@ (lastPublished isAvailable: %{public,bool}d, fromCurrentBoot: %{public,bool}d, mode: %{public}@, locale: %{public}@)"
+ "%s #siriAIUpsell dialogIdentifier=%@ show=%d"
+ "%s #siriAIUpsell dialogIdentifier=%@ skipped: the view carries a dialog"
+ "%s #siriAIUpsell shouldShow=0: CarPlay"
+ "%s #siriAIUpsell shouldShow=0: feature flag is off"
+ "%s Recorded audio cleanup deadline overridden to %.1f s"
+ "%s Recording context for %@ outlived its session by %.0f s; removing its audio"
+ "%s Unusable %s directory path; skipping its cleanup for this session"
+ "%s Unusable speech audio directory path from %s; leaving it out (rdar://183886563)"
+ "-[ADAssetManager _beginAwaitingToolboxReadinessForLocale:]_block_invoke_2"
+ "-[ADRecordedAudioCleaner _moveAsideAndSweepDirectories:]"
+ "-[ADRecordedAudioCleaner _removeRecordedAudioOfContexts:inDirectory:]_block_invoke"
+ "-[ADRecordedAudioCleaner _usableDirectoryPath:named:]"
+ "-[ADSiriCapabilitiesStore carryForwardPriorToolboxReadinessWhileAwaitingFreshResult:localeIdentifier:]"
+ "33"
+ "@\"NSString\"8@?0"
+ "@32@0:8@16r*24"
+ "@56@0:8@?16@?24@?32@?40d48"
+ "ADApplySiriAIUpsellToCommand"
+ "ADRecordedAudioCleaner"
+ "ADRecordedAudioCleanerRecording"
+ "ADSiriAIUpsellShouldShow"
+ "COMMON#foundNoNamedAddressForContact"
+ "COMMON#gibberish"
+ "COMMON#unableToRespond"
+ "I couldn't find an answer for that. Siri AI can find and explain more. You can turn it on in Settings."
+ "I didn't catch that. Siri AI is better at understanding how you actually talk. You can turn it on in Settings."
+ "I don't have a previous result to work from. Siri AI remembers what we've worked out and can build on it. You can turn it on in Settings."
+ "I don't have those contact details. Siri AI can use more of what it knows about you and your contacts. You can turn it on in Settings."
+ "I'm not sure how to help with that directly. Siri AI can answer many questions itself, without sending you to the web. You can turn it on in Settings."
+ "I'm not sure what you want me to do. Siri AI can understand and act on far more kinds of requests. You can turn it on in Settings."
+ "I’m not sure I understand. You can upgrade to Siri AI in Siri Settings."
+ "MATH#noPreviousValue"
+ "MobileAssistantDaemons-3615.1.3"
+ "Recorded Audio Cleanup Deadline"
+ "RecordedAudio"
+ "Sorry, I can't help with that one. Siri AI can help with a lot more. You can turn it on in Settings."
+ "Sorry, I can’t help with that. You can upgrade to Siri AI in Siri Settings."
+ "T@\"CSSiriSpeechRecordingContext\",W,N,V_context"
+ "T@\"NSString\",C,N,V_sessionUUID"
+ "TOOLBOX_PENDING"
+ "TrimmedAudio"
+ "WEBINDEX#noResultsResponse"
+ "_ADRecordedAudioCleanerOwnedAudioDeadline"
+ "_beginAwaitingToolboxReadinessForLocale:"
+ "_cleanupQueue"
+ "_keepsRecordedAudioProvider"
+ "_moveAsideAndSweepDirectories:"
+ "_ownedAudioDeadline"
+ "_recordedAudioDirectoryPathProvider"
+ "_removeRecordedAudioOfContexts:inDirectory:"
+ "_sessionUUID"
+ "_toolboxReadinessAwaitedLocales"
+ "_toolboxReadinessFirstAnswerBackstopSeconds"
+ "_trimmedAudioDirectoryPathProvider"
+ "_ttrAudioLoggingEnabledProvider"
+ "_usableDirectoryPath:named:"
+ "canned#mlCannedCommand"
+ "canned#mlCannedNotSure"
+ "canned#mlCannedSorry"
+ "canned#mlCannedWhoMe"
+ "carrying the last known toolbox state (ready) forward for this pass"
+ "cleanUpAfterSessionEndedWithRecordingContexts:"
+ "common#unknownIntent"
+ "common#unknownIntentWithWebSearch"
+ "dialog"
+ "fromCurrentBoot"
+ "gibberish#firstUnintelligibleInput"
+ "https://seed.siri.apple.com"
+ "initWithTrimmedAudioDirectoryPathProvider:recordedAudioDirectoryPathProvider:ttrAudioLoggingEnabledProvider:keepsRecordedAudioProvider:ownedAudioDeadline:"
+ "reading it as not ready, as before"
+ "removeAudioLeftByAnEarlierProcess"
+ "setCanUseServerTTS:"
+ "setSessionUUID:"
+ "setSpeakableText:"
+ "sharedCleaner"
+ "siriAIPromptFromSiriClassicEnabled"
+ "unsupportedFeatureIdiomDucs#unsupportedGeneric"
- "%s Unusable speech audio directory path from %s; skipping its cleanup for this session (rdar://183886563)"
- "21"
- "ADCommandCenter.SpeechCaptureCleanupQueue"
- "MobileAssistantDaemons-3610.19.4.14.1"
- "_ADCommandCenterMoveSpeechAudioDirectoryAsideForCleanup"
- "_cleanUpAudioDirectoriesAsynchronously:"
```
