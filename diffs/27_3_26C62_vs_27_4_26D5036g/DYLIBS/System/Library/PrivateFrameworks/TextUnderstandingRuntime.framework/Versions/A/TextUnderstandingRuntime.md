## TextUnderstandingRuntime

> `/System/Library/PrivateFrameworks/TextUnderstandingRuntime.framework/Versions/A/TextUnderstandingRuntime`

```diff

-195.5.0.0.0
-  __TEXT.__text: 0x21a634
+195.7.0.0.0
+  __TEXT.__text: 0x223d60
   __TEXT.__objc_methlist: 0x744
-  __TEXT.__const: 0x13698
-  __TEXT.__constg_swiftt: 0x38cc
-  __TEXT.__swift5_typeref: 0x4fcd
+  __TEXT.__const: 0x138d8
+  __TEXT.__constg_swiftt: 0x3a04
+  __TEXT.__swift5_typeref: 0x5101
   __TEXT.__swift5_builtin: 0xf0
-  __TEXT.__swift5_reflstr: 0x308c
-  __TEXT.__swift5_fieldmd: 0x41e8
+  __TEXT.__swift5_reflstr: 0x311c
+  __TEXT.__swift5_fieldmd: 0x42e8
   __TEXT.__swift5_assocty: 0x1000
   __TEXT.__swift5_proto: 0x10f4
-  __TEXT.__swift5_types: 0x4d8
-  __TEXT.__swift_as_entry: 0x5dc
-  __TEXT.__swift_as_ret: 0x7dc
-  __TEXT.__swift_as_cont: 0xd84
-  __TEXT.__cstring: 0x4ca2
-  __TEXT.__oslogstring: 0x8dfa
-  __TEXT.__swift5_capture: 0x269c
-  __TEXT.__swift5_protos: 0x94
+  __TEXT.__swift5_types: 0x4ec
+  __TEXT.__swift_as_entry: 0x63c
+  __TEXT.__swift_as_ret: 0x84c
+  __TEXT.__swift_as_cont: 0xe30
+  __TEXT.__cstring: 0x4db2
+  __TEXT.__oslogstring: 0x8eda
+  __TEXT.__swift5_capture: 0x2720
+  __TEXT.__swift5_protos: 0x9c
   __TEXT.__gcc_except_tab: 0x40
-  __TEXT.__unwind_info: 0x8e58
-  __TEXT.__eh_frame: 0x1571c
+  __TEXT.__unwind_info: 0x90e0
+  __TEXT.__eh_frame: 0x1617c
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
   __DATA_CONST.__const: 0x3d8
-  __DATA_CONST.__objc_classlist: 0x140
+  __DATA_CONST.__objc_classlist: 0x150
   __DATA_CONST.__objc_protolist: 0xc8
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_selrefs: 0xf28
   __DATA_CONST.__objc_protorefs: 0x68
   __DATA_CONST.__got: 0x0
-  __AUTH_CONST.__const: 0x10368
+  __AUTH_CONST.__const: 0x10de8
   __AUTH_CONST.__cfstring: 0xe0
-  __AUTH_CONST.__objc_const: 0x2ae8
-  __AUTH_CONST.__auth_got: 0x41b8
-  __AUTH.__objc_data: 0x120
-  __AUTH.__data: 0x1000
-  __DATA.__data: 0x3140
-  __DATA.__bss: 0x1be10
+  __AUTH_CONST.__objc_const: 0x2c70
+  __AUTH_CONST.__auth_got: 0x4238
+  __AUTH.__objc_data: 0x170
+  __AUTH.__data: 0x1160
+  __DATA.__data: 0x3170
+  __DATA.__bss: 0x1bc90
   __DATA.__common: 0x178
   __DATA_DIRTY.__objc_data: 0x530
   __DATA_DIRTY.__data: 0x3678
   __DATA_DIRTY.__bss: 0x3700
-  __DATA_DIRTY.__common: 0x3a0
+  __DATA_DIRTY.__common: 0x398
   - /System/Library/Frameworks/Combine.framework/Versions/A/Combine
   - /System/Library/Frameworks/Contacts.framework/Versions/A/Contacts
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /System/Library/PrivateFrameworks/PromptKit.framework/Versions/A/PromptKit
   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /System/Library/PrivateFrameworks/SpotlightReceiver.framework/Versions/A/SpotlightReceiver
+  - /System/Library/PrivateFrameworks/TCC.framework/Versions/A/TCC
   - /System/Library/PrivateFrameworks/TextUnderstanding.framework/Versions/A/TextUnderstanding
   - /System/Library/PrivateFrameworks/TextUnderstandingFoundation.framework/Versions/A/TextUnderstandingFoundation
   - /System/Library/PrivateFrameworks/TextUnderstandingShared.framework/Versions/A/TextUnderstandingShared

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 12390
-  Symbols:   387
-  CStrings:  1001
+  Functions: 12599
+  Symbols:   388
+  CStrings:  1014
 
Symbols:
+ _TCCAccessCopyBundleIdentifiersDisabledForService
+ _kTCCServiceSiriAccess
- _kSGSuggestionsSettingsChanged
CStrings:
+ "CarKeyDataExtract.session"
+ "CarKeyDataExtractAdapter"
+ "CarKeyDataExtractAdapter: formatting document input failed: %@"
+ "CarKeyDataExtractAdapter: generateConstrained failed: %@"
+ "Eligibility: Document cannot be processed because it is from %s which the user has added to Siri Excluded Apps"
+ "Exclamation Points"
+ "ExclamationPoints"
+ "PunctuationBuckets"
+ "PunctuationEntry"
+ "PunctuationEntryChoice"
+ "PunctuationUsageProfile: failed to build the entry schema, using untyped entries: %@"
+ "SettingsObserver: observed a change to Siri Excluded Apps, issuing deletions for all of these newly blocked apps: %{private}s"
+ "TopicsProcessor: model call timed out after %s"
+ "com.apple.tcc.access.changed"
+ "com.apple.textUnderstanding.CarKeyDataExtraction"
+ "punctuation_name"
+ "v11 token counting not implemented for CarKeyDataExtractAdapter"
- "Eligibility: Document cannot be processed because it is from %s for which the user has disabled the \"Learn from this App\" toggle"
- "SettingsObserver: observed a change to \"Learn from this App\" toggles, issuing deletions for all of these newly blocked apps: %{private}s"
- "SiriCanLearnFromAppBlacklist"
- "com.apple.textComposition.OpenEndedExtract.carkey"
```
