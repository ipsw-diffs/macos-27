## corespeechd

> `/System/Library/PrivateFrameworks/CoreSpeech.framework/corespeechd`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-3610.19.5.0.0
-  __TEXT.__text: 0x184078
-  __TEXT.__auth_stubs: 0x1440
+3610.19.5.14.1
+  __TEXT.__text: 0x18438c
+  __TEXT.__auth_stubs: 0x1450
   __TEXT.__lazy_helpers: 0xa8
-  __TEXT.__objc_stubs: 0x21d40
-  __TEXT.__objc_methlist: 0x1bd80
+  __TEXT.__objc_stubs: 0x21dc0
+  __TEXT.__objc_methlist: 0x1bdf8
   __TEXT.__const: 0x398
   __TEXT.__dlopen_cstrs: 0x126
   __TEXT.__gcc_except_tab: 0x2de4
-  __TEXT.__cstring: 0x2f757
-  __TEXT.__objc_methname: 0x47fed
-  __TEXT.__oslogstring: 0x28bdb
+  __TEXT.__cstring: 0x2f72e
+  __TEXT.__objc_methname: 0x48306
+  __TEXT.__oslogstring: 0x28c7b
   __TEXT.__objc_classname: 0x39e8
-  __TEXT.__objc_methtype: 0x9195
+  __TEXT.__objc_methtype: 0x917d
   __TEXT.__unwind_info: 0x72c8
   __DATA_CONST.__const: 0x65e0
-  __DATA_CONST.__cfstring: 0x8a60
+  __DATA_CONST.__cfstring: 0x8a80
   __DATA_CONST.__objc_classlist: 0x9d0
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x5d8

   __DATA_CONST.__objc_intobj: 0xd20
   __DATA_CONST.__objc_arrayobj: 0x168
   __DATA_CONST.__objc_doubleobj: 0x60
-  __DATA_CONST.__auth_got: 0xa38
-  __DATA_CONST.__got: 0x13e0
+  __DATA_CONST.__auth_got: 0xa40
+  __DATA_CONST.__got: 0x13e8
   __DATA_CONST.__auth_ptr: 0x8
-  __DATA.__objc_const: 0x2bb08
-  __DATA.__objc_selrefs: 0xceb0
-  __DATA.__objc_ivar: 0x2228
+  __DATA.__objc_const: 0x2bbf8
+  __DATA.__objc_selrefs: 0xcf00
+  __DATA.__objc_ivar: 0x223c
   __DATA.__objc_data: 0x6220
   __DATA.__lazy_load_got: 0x10
   __DATA.__data: 0x4624

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 10529
-  Symbols:   969
-  CStrings:  17097
+  Functions: 10539
+  Symbols:   971
+  CStrings:  17120
 
Symbols:
+ _AFDeviceIsLinwoodCapableWithAsrOnServer
+ _OBJC_CLASS_$_CESRServerSpeechRecognizer
CStrings:
+ "%s %@ created server speech recognizer %@"
+ "%s Added %{public}lu packets to the server speech recognizer (total: %{public}lu packets, %.3f seconds)"
+ "%s Added %{public}lu samples to opus converter"
+ "%s Created opusConverter: %@"
+ "%s Received empty packets array from audio converter"
+ "%s Triggering asset refresh at Siri UI dismissal, for rootRequestId:%@"
+ "%s assistantd sends server ASR audio for %{public}@; not encoding it here"
+ "-[CSAttSiriSpeechRecognitionNode _opusConverter]"
+ "-[CSAttSiriSpeechRecognitionNode audioConverterDidConvertPackets:packets:durationInSec:timestamp:arrivalTimestampToAudioRecorder:]"
+ "-[CSIntuitiveConvRequestHandler dismissAttendingRequestedForRootRequest:]"
+ "T@\"CSFAudioConverter\",&,N,V_opusConverter"
+ "TB,N,V_isDeviceLinwoodCapableWithAsrOnServer"
+ "TB,N,V_serverAudioSentByClient"
+ "TQ,N,V_serverSpeechRecognizerTotalPacketsDelivered"
+ "Td,N,V_serverSpeechRecognizerTotalProcessedAudioDuration"
+ "_isDeviceLinwoodCapableWithAsrOnServer"
+ "_opusConverter"
+ "_serverAudioSentByClient"
+ "_serverSpeechRecognizerTotalPacketsDelivered"
+ "_serverSpeechRecognizerTotalProcessedAudioDuration"
+ "addAudioPackets:totalPacketsDelivered:totalProcessedAudioDuration:packetRecordedTime:packetReadyUpstreamTime:"
+ "dismissAttendingRequestedForRootRequest:"
+ "isDeviceLinwoodCapableWithAsrOnServer"
+ "serverASR"
+ "serverAudioSentByClient"
+ "serverSpeechRecognizerTotalPacketsDelivered"
+ "serverSpeechRecognizerTotalProcessedAudioDuration"
+ "setIsDeviceLinwoodCapableWithAsrOnServer:"
+ "setOpusConverter:"
+ "setServerAudioSentByClient:"
+ "setServerSpeechRecognizerTotalPacketsDelivered:"
+ "setServerSpeechRecognizerTotalProcessedAudioDuration:"
- "%s Sending Siri UI dismissal updates to listeners for rootRequestId: %@"
- "%s Triggering asset refresh at Siri UI dismissal, for rootRequestId:%@, requestIdOriginatedFromClient: %i"
- "%s UI dismissal for stale session %@ does not match current session %@. Skipping."
- "-[CSAttendingStatesProvidingProxy dismissAttendingForRootRequestId:]_block_invoke"
- "-[CSIntuitiveConvRequestHandler dismissAttendingRequestedForRootRequest:requestIdOriginatedFromClient:]"
- "-[CSIntuitiveConvRequestHandler dismissAttendingRequestedForRootRequest:requestIdOriginatedFromClient:]_block_invoke_2"
- "dismissAttendingForRootRequestId:"
- "dismissAttendingRequestedForRootRequest:requestIdOriginatedFromClient:"
- "v28@0:8@\"NSString\"16B24"
```
