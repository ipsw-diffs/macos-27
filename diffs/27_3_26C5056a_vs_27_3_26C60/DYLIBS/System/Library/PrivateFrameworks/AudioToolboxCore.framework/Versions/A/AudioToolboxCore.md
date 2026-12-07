## AudioToolboxCore

> `/System/Library/PrivateFrameworks/AudioToolboxCore.framework/Versions/A/AudioToolboxCore`

```diff

 1638.308.0.0.0
-  __TEXT.__text: 0x2ff1cc
+  __TEXT.__text: 0x2ff260
   __TEXT.__realtime: 0x37c28
   __TEXT.__objc_methlist: 0x3884
   __TEXT.__const: 0x1cc3a
   __TEXT.__dlopen_cstrs: 0x568
   __TEXT.__gcc_except_tab: 0x288f0
-  __TEXT.__cstring: 0x1de9e
+  __TEXT.__cstring: 0x1e08f
   __TEXT.__oslogstring: 0x15671
   __TEXT.__dof_AudioTool: 0x4f1
   __TEXT.__dof_AUHosting: 0x432

   - /usr/lib/libxml2.2.dylib
   Functions: 12759
   Symbols:   20858
-  CStrings:  6754
+  CStrings:  6760
 
Symbols:
+ __ZN13WAVEAudioFile17FindAssocDataNameEjPKhiRPKcRjS5_
- __ZN13WAVEAudioFile17FindAssocDataNameEjPKhiRPKcRj
Functions:
~ __ZN15FLACAudioStream15GeneratePacketsER27AudioFileStreamContinuation : 1844 -> 1864
~ __ZN13WAVEAudioFile13GetMarkerListEPjP19AudioFileMarkerListb : 640 -> 648
~ __ZN13WAVEAudioFile17FindAssocDataNameEjPKhiRPKcRj -> __ZN13WAVEAudioFile17FindAssocDataNameEjPKhiRPKcRjS5_ : 236 -> 324
~ __ZN13WAVEAudioFile13SetMarkerListEjPK19AudioFileMarkerList : 1332 -> 1328
~ __ZN13WAVEAudioFile17GetInfoDictionaryEP14CACFDictionary : 832 -> 868
CStrings:
+ "PRECONDITION FAILURE (std::logic_error) [!mCookie.empty() is false]"
+ "PRECONDITION FAILURE (std::logic_error) [!mFileName.empty() is false]"
+ "PRECONDITION FAILURE (std::logic_error) [inCookie != nullptr is false]"
+ "PRECONDITION FAILURE (std::logic_error) [inCookieSize != 0 is false]"
+ "PRECONDITION FAILURE (std::logic_error) [inTapPoint < kTapPointCount is false]"
+ "PRECONDITION FAILURE (std::logic_error) [mClientFormat.mFormatID != 0 is false]"
+ "PRECONDITION FAILURE (std::logic_error) [mClientFormat.mFormatID != kAudioFormatLinearPCM is false]"
- "PRECONDITION FAILURE (std::logic_error)"
```
