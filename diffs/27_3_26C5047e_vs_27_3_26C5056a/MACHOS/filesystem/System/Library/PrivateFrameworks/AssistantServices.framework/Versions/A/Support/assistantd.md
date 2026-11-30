## assistantd

> `/System/Library/PrivateFrameworks/AssistantServices.framework/Versions/A/Support/assistantd`

### Sections with Same Size but Changed Content

- `__TEXT.__gcc_except_tab`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-3610.19.2.4.1
-  __TEXT.__text: 0x5665e4
-  __TEXT.__auth_stubs: 0x34e0
-  __TEXT.__objc_stubs: 0x46c60
-  __TEXT.__objc_methlist: 0x23444
-  __TEXT.__cstring: 0x503ec
+3610.19.4.14.1
+  __TEXT.__text: 0x566af4
+  __TEXT.__auth_stubs: 0x34f0
+  __TEXT.__objc_stubs: 0x46d20
+  __TEXT.__objc_methlist: 0x2345c
+  __TEXT.__cstring: 0x50460
   __TEXT.__const: 0xa2f78
   __TEXT.__dlopen_cstrs: 0x4e2
   __TEXT.__gcc_except_tab: 0x494c
-  __TEXT.__oslogstring: 0x4970b
+  __TEXT.__oslogstring: 0x497cc
   __TEXT.__objc_classname: 0x4ec1
-  __TEXT.__objc_methname: 0x624ed
+  __TEXT.__objc_methname: 0x625a0
   __TEXT.__objc_methtype: 0xf300
   __TEXT.__ustring: 0xb6
-  __TEXT.__unwind_info: 0xcff0
+  __TEXT.__unwind_info: 0xcff8
   __TEXT.__eh_frame: 0x140
   __DATA_CONST.__const: 0x246d0
-  __DATA_CONST.__cfstring: 0x126e0
+  __DATA_CONST.__cfstring: 0x12700
   __DATA_CONST.__objc_classlist: 0xcf0
   __DATA_CONST.__objc_catlist: 0x638
   __DATA_CONST.__objc_protolist: 0x6a8

   __DATA_CONST.__objc_dictobj: 0x2f8
   __DATA_CONST.__objc_doubleobj: 0x20
   __DATA_CONST.__objc_floatobj: 0x30
-  __DATA_CONST.__auth_got: 0x1a80
-  __DATA_CONST.__got: 0x3b20
+  __DATA_CONST.__auth_got: 0x1a88
+  __DATA_CONST.__got: 0x3b28
   __DATA_CONST.__auth_ptr: 0x20
   __DATA.__objc_const: 0x33db0
-  __DATA.__objc_selrefs: 0x150f0
+  __DATA.__objc_selrefs: 0x15110
   __DATA.__objc_ivar: 0x271c
   __DATA.__objc_data: 0x8160
   __DATA.__data: 0x5b50

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libresolv.9.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 14764
-  Symbols:   2846
-  CStrings:  27546
+  Functions: 14766
+  Symbols:   2848
+  CStrings:  27555
 
Symbols:
+ _AFDeviceIsLinwoodCapableWithAsrOnServer
+ _OBJC_CLASS_$_AFSpeechConnectionRequestContext
CStrings:
+ "%s #AsrOnServer Routing %@ to %@ instead of the request dispatcher"
+ "%s SpeechManager will not notify delegate that the last audio buffer was received when HomePod is running with ASR on server."
+ "-[ADCommandCenter _serviceForServerAsrCommand:resolvedService:]"
+ "35"
+ "ADMultiUserExplicitContentDidChangeNotification"
+ "MobileAssistantDaemons-3610.19.4.14.1"
+ "_allowExplicitContentForUser:homeKitValue:"
+ "_serviceForServerAsrCommand:resolvedService:"
+ "didFinishRecognitionWithStatistics:error:forRequestContext:"
+ "initWithRequestId:inputOrigin:"
- "MobileAssistantDaemons-3610.19.2.4.1"
```
