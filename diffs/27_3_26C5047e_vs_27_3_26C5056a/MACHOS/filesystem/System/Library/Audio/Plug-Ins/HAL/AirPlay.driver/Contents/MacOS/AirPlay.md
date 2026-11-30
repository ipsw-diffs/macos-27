## AirPlay

> `/System/Library/Audio/Plug-Ins/HAL/AirPlay.driver/Contents/MacOS/AirPlay`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-1015.8.1.0.0
-  __TEXT.__text: 0xa760
+1015.8.1.5.3
+  __TEXT.__text: 0xa6dc
   __TEXT.__auth_stubs: 0x940
-  __TEXT.__const: 0xb4
+  __TEXT.__const: 0xac
   __TEXT.__cstring: 0x2a39
   __TEXT.__oslogstring: 0x4b
   __TEXT.__unwind_info: 0x398
   __DATA_CONST.__const: 0x3e8
   __DATA_CONST.__cfstring: 0x2a0
   __DATA_CONST.__auth_got: 0x4a0
-  __DATA_CONST.__got: 0x1e0
+  __DATA_CONST.__got: 0x1e8
   __DATA.__data: 0x158
   __DATA.__bss: 0x90
   - /System/Library/Frameworks/CoreAudio.framework/Versions/A/CoreAudio

   - /System/Library/PrivateFrameworks/CoreUtils.framework/Versions/A/CoreUtils
   - /usr/lib/libSystem.B.dylib
   Functions: 226
-  Symbols:   215
+  Symbols:   216
   CStrings:  203
 
Symbols:
+ _kAPEndpointStreamProperty_IsP2PConnection
Functions:
~ sub_696c : 3332 -> 3200
```
