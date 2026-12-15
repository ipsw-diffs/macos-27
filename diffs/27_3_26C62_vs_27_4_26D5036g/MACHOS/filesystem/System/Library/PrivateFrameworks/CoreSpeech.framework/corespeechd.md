## corespeechd

> `/System/Library/PrivateFrameworks/CoreSpeech.framework/corespeechd`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-3610.19.5.14.1
-  __TEXT.__text: 0x18438c
+3615.1.4.0.0
+  __TEXT.__text: 0x1848b4
   __TEXT.__auth_stubs: 0x1450
   __TEXT.__lazy_helpers: 0xa8
-  __TEXT.__objc_stubs: 0x21dc0
-  __TEXT.__objc_methlist: 0x1bdf8
+  __TEXT.__objc_stubs: 0x21e20
+  __TEXT.__objc_methlist: 0x1be20
   __TEXT.__const: 0x398
   __TEXT.__dlopen_cstrs: 0x126
-  __TEXT.__gcc_except_tab: 0x2de4
-  __TEXT.__cstring: 0x2f72e
-  __TEXT.__objc_methname: 0x48306
-  __TEXT.__oslogstring: 0x28c7b
+  __TEXT.__gcc_except_tab: 0x2e34
+  __TEXT.__cstring: 0x2f813
+  __TEXT.__objc_methname: 0x48385
+  __TEXT.__oslogstring: 0x28cce
   __TEXT.__objc_classname: 0x39e8
   __TEXT.__objc_methtype: 0x917d
-  __TEXT.__unwind_info: 0x72c8
+  __TEXT.__unwind_info: 0x72e0
   __DATA_CONST.__const: 0x65e0
   __DATA_CONST.__cfstring: 0x8a80
   __DATA_CONST.__objc_classlist: 0x9d0

   __DATA_CONST.__got: 0x13e8
   __DATA_CONST.__auth_ptr: 0x8
   __DATA.__objc_const: 0x2bbf8
-  __DATA.__objc_selrefs: 0xcf00
+  __DATA.__objc_selrefs: 0xcf18
   __DATA.__objc_ivar: 0x223c
   __DATA.__objc_data: 0x6220
   __DATA.__lazy_load_got: 0x10

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 10539
+  Functions: 10543
   Symbols:   971
-  CStrings:  17120
+  CStrings:  17126
 
CStrings:
+ "%s TSSD: reference voice profile was not ready within %.3f seconds, target skipped"
+ "-[CSAttSiriInRequestSpkrIdNode _addReferenceVoiceProfileAndWait:withReferenceAudio:context:]"
+ "-[CSAttSiriInRequestSpkrIdNode _addReferenceVoiceProfileAndWait:withReferenceAudio:context:]_block_invoke"
+ "-[CSBuiltInVoiceTrigger _stopAPVoiceTriggerWithCompletion:]"
+ "-[CSBuiltInVoiceTrigger _stopAPVoiceTriggerWithCompletion:]_block_invoke"
+ "_addReferenceVoiceProfileAndWait:withReferenceAudio:context:"
+ "_shouldWaitForReferenceProfile"
+ "_stopAPVoiceTriggerWithCompletion:"
- "-[CSBuiltInVoiceTrigger _stopAPVoiceTrigger]"
- "-[CSBuiltInVoiceTrigger _stopAPVoiceTrigger]_block_invoke"
```
