## AudioSessionServer

> `/System/Library/PrivateFrameworks/AudioSessionServer.framework/Versions/A/AudioSessionServer`

```diff

 449.306.0.0.0
-  __TEXT.__text: 0x53570
+  __TEXT.__text: 0x53664
   __TEXT.__realtime: 0x40
   __TEXT.__objc_methlist: 0x934
   __TEXT.__const: 0xaf0
-  __TEXT.__gcc_except_tab: 0x8018
+  __TEXT.__gcc_except_tab: 0x802c
   __TEXT.__cstring: 0x3635
-  __TEXT.__oslogstring: 0x58ff
+  __TEXT.__oslogstring: 0x5956
   __TEXT.__dlopen_cstrs: 0x6a
   __TEXT.__unwind_info: 0x2750
   __TEXT.__objc_stubs: 0x0

   __DATA_CONST.__objc_selrefs: 0x7e0
   __DATA_CONST.__objc_superrefs: 0x28
   __DATA_CONST.__objc_arraydata: 0x40
-  __DATA_CONST.__got: 0x6b0
+  __DATA_CONST.__got: 0x6b8
   __AUTH_CONST.__const: 0x1258
   __AUTH_CONST.__cfstring: 0x10c0
   __AUTH_CONST.__objc_const: 0xb70

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   Functions: 1293
-  Symbols:   2351
-  CStrings:  849
+  Symbols:   2352
+  CStrings:  850
 
Symbols:
+ _kMXSessionProperty_ClientPID
Functions:
~ ___101-[AVAudioSessionRemoteXPCClient setProperties:values:MXProperties:batchStrategy:genericMXPipe:reply:]_block_invoke : 3368 -> 3444
~ -[AVAudioSessionRemoteXPCClient setIONode:playState:modes:reply:] : 432 -> 600
CStrings:
+ "%25s:%-5d IONodeSession privileged play state modes (0x%lx) are not permitted over XPC"
```
