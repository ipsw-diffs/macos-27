## _MusicKitInternal_AppIntents

> `/System/Library/PrivateFrameworks/_MusicKitInternal_AppIntents.framework/Versions/A/_MusicKitInternal_AppIntents`

```diff

-4026.300.21.0.0
-  __TEXT.__text: 0xb4a20
+4026.400.13.0.0
+  __TEXT.__text: 0xb5500
   __TEXT.__objc_methlist: 0x11c
-  __TEXT.__const: 0xc672
-  __TEXT.__cstring: 0x258e
-  __TEXT.__swift5_typeref: 0x377c
-  __TEXT.__swift5_reflstr: 0x1d1d
-  __TEXT.__swift5_assocty: 0xe70
-  __TEXT.__constg_swiftt: 0x1540
-  __TEXT.__swift5_fieldmd: 0x1b44
+  __TEXT.__const: 0xc812
   __TEXT.__oslogstring: 0x24e2
+  __TEXT.__swift5_typeref: 0x37e0
+  __TEXT.__cstring: 0x24ce
+  __TEXT.__swift5_reflstr: 0x1d2d
+  __TEXT.__swift5_assocty: 0xe70
+  __TEXT.__constg_swiftt: 0x1588
+  __TEXT.__swift5_fieldmd: 0x1b94
   __TEXT.__swift5_protos: 0x24
-  __TEXT.__swift5_proto: 0xaf8
-  __TEXT.__swift5_types: 0x1e8
+  __TEXT.__swift5_proto: 0xb10
+  __TEXT.__swift5_types: 0x1f0
   __TEXT.__swift_as_entry: 0x34c
   __TEXT.__swift_as_ret: 0x3a0
   __TEXT.__swift_as_cont: 0x544
   __TEXT.__swift5_capture: 0x518
   __TEXT.__swift5_builtin: 0x28
   __TEXT.__swift5_mpenum: 0x18
-  __TEXT.__unwind_info: 0x4458
+  __TEXT.__unwind_info: 0x4490
   __TEXT.__eh_frame: 0x6904
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __DATA_CONST.__objc_selrefs: 0x228
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__got: 0x0
-  __AUTH_CONST.__const: 0x4d88
+  __AUTH_CONST.__const: 0x4dc8
   __AUTH_CONST.__objc_const: 0x308
-  __AUTH_CONST.__auth_got: 0x1538
+  __AUTH_CONST.__auth_got: 0x1558
   __AUTH.__objc_data: 0x100
   __AUTH.__data: 0x590
-  __DATA.__data: 0x2138
-  __DATA.__bss: 0x10310
+  __DATA.__data: 0x21a0
+  __DATA.__bss: 0x10610
   __DATA.__common: 0x58
-  __DATA_DIRTY.__data: 0xfa8
+  __DATA_DIRTY.__data: 0xfb8
   __DATA_DIRTY.__common: 0x20
   __DATA_DIRTY.__bss: 0x4c80
   - /System/Library/Frameworks/AppIntents.framework/Versions/A/AppIntents

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 5937
-  Symbols:   2201
+  Functions: 5953
+  Symbols:   2212
   CStrings:  411
 
Symbols:
+ _OBJC_CLASS_$_NSNumber
+ _associated conformance 28_MusicKitInternal_AppIntents0A16ItemSnippetModelV0F4TypeO0A15VideoCodingKeys019_22B59A278892E972D1P12D917A417C970LLOs0K3KeyAAs23CustomStringConvertible
+ _associated conformance 28_MusicKitInternal_AppIntents0A16ItemSnippetModelV0F4TypeO0A15VideoCodingKeys019_22B59A278892E972D1P12D917A417C970LLOs0K3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 28_MusicKitInternal_AppIntents0A16ItemSnippetModelV0F4TypeO17ConcertCodingKeys019_22B59A278892E972D1P12D917A417C970LLOs0K3KeyAAs23CustomStringConvertible
+ _associated conformance 28_MusicKitInternal_AppIntents0A16ItemSnippetModelV0F4TypeO17ConcertCodingKeys019_22B59A278892E972D1P12D917A417C970LLOs0K3KeyAAs28CustomDebugStringConvertible
+ _symbolic _____ 28_MusicKitInternal_AppIntents0A16ItemSnippetModelV0F4TypeO0A15VideoCodingKeys019_22B59A278892E972D1P12D917A417C970LLO
+ _symbolic _____ 28_MusicKitInternal_AppIntents0A16ItemSnippetModelV0F4TypeO17ConcertCodingKeys019_22B59A278892E972D1P12D917A417C970LLO
+ _symbolic _____y_____G s22KeyedDecodingContainerV 28_MusicKitInternal_AppIntents0D16ItemSnippetModelV0I4TypeO0D15VideoCodingKeys019_22B59A278892E972D1S12D917A417C970LLO
+ _symbolic _____y_____G s22KeyedDecodingContainerV 28_MusicKitInternal_AppIntents0D16ItemSnippetModelV0I4TypeO17ConcertCodingKeys019_22B59A278892E972D1S12D917A417C970LLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 28_MusicKitInternal_AppIntents0D16ItemSnippetModelV0I4TypeO0D15VideoCodingKeys019_22B59A278892E972D1S12D917A417C970LLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 28_MusicKitInternal_AppIntents0D16ItemSnippetModelV0I4TypeO17ConcertCodingKeys019_22B59A278892E972D1S12D917A417C970LLO
CStrings:
+ "Generate a new music playlist"
+ "Generates a new music playlist, using a description of songs to add. Use this method when the user asks for a category or description of songs to add to the playlist, like an activity, mood, vibe or songs similar to another song, album or artist, rather than specific sets of songs to add.\nThis method should also be used if the user asks to modify an existing catalog playlist, which should then be provided in the referencePlaylist parameter.\nMake sure to pass along the user's instructions for what modifications to make in the content description."
- "Generate a new music playlist or update an existing playlist using a description of songs to add. Use this method when the user asks for a category or description of songs to add to the playlist, rather than specific sets of entities to add"
- "Generates a new music playlist, using a description of songs to add. Use this method when the user asks for a category or description of songs to add to the playlist, like an activity, mood or vibe, rather than specific sets of entities to add, such as songs or artists.\nThis method should also be used if the user asks to modify an existing catalog playlist, which should then be provided in the referencePlaylist parameter.\nMake sure to pass along the user's instructions for what modifications to make in the content description."
```
