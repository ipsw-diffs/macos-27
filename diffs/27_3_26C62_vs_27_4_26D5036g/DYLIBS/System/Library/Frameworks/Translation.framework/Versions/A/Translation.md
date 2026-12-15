## Translation

> `/System/Library/Frameworks/Translation.framework/Versions/A/Translation`

```diff

-397.3.2.0.0
-  __TEXT.__text: 0x5fd8c
-  __TEXT.__objc_methlist: 0x5e88
+397.6.1.0.0
+  __TEXT.__text: 0x5fdfc
+  __TEXT.__objc_methlist: 0x5eb8
   __TEXT.__const: 0xfa0
-  __TEXT.__cstring: 0x34a4
+  __TEXT.__cstring: 0x34b4
   __TEXT.__oslogstring: 0x5336
   __TEXT.__gcc_except_tab: 0xb4c
   __TEXT.__ustring: 0x90

   __DATA_CONST.__objc_catlist: 0x38
   __DATA_CONST.__objc_protolist: 0x98
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x28c8
+  __DATA_CONST.__objc_selrefs: 0x28d8
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x2b0
   __DATA_CONST.__objc_arraydata: 0x1a0
   __DATA_CONST.__got: 0x5c8
   __AUTH_CONST.__const: 0x2c70
-  __AUTH_CONST.__cfstring: 0x3ee0
-  __AUTH_CONST.__objc_const: 0xc1d8
+  __AUTH_CONST.__cfstring: 0x3f00
+  __AUTH_CONST.__objc_const: 0xc238
   __AUTH_CONST.__objc_arrayobj: 0xf0
   __AUTH_CONST.__objc_intobj: 0x90
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__auth_got: 0x928
   __AUTH.__objc_data: 0x98
   __AUTH.__data: 0x338
-  __DATA.__objc_ivar: 0x8f0
+  __DATA.__objc_ivar: 0x8f8
   __DATA.__data: 0xba8
   __DATA.__bss: 0x1080
   __DATA.__common: 0x30

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 2967
-  Symbols:   5345
-  CStrings:  957
+  Functions: 2971
+  Symbols:   5353
+  CStrings:  958
 
Symbols:
+ -[_LTSpeechTranslationRequest drainOnEndAudio]
+ -[_LTSpeechTranslationRequest setDrainOnEndAudio:]
+ -[_LTTranslationContext drainOnEndAudio]
+ -[_LTTranslationContext setDrainOnEndAudio:]
+ _OBJC_IVAR_$__LTSpeechTranslationRequest._drainOnEndAudio
+ _OBJC_IVAR_$__LTTranslationContext._drainOnEndAudio
+ _objc_msgSend$drainOnEndAudio
+ _objc_msgSend$setDrainOnEndAudio:
CStrings:
+ "drainOnEndAudio"
```
