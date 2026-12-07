## AppleProResHWDecoder

> `/System/Library/Video/Plug-Ins/AppleProResHWDecoder.bundle/Contents/MacOS/AppleProResHWDecoder`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`

```diff

 627.0.0.0.0
-  __TEXT.__text: 0x20b4c
+  __TEXT.__text: 0x20e74
   __TEXT.__auth_stubs: 0xa50
   __TEXT.__const: 0x743c0
-  __TEXT.__gcc_except_tab: 0x474
-  __TEXT.__cstring: 0x1161
-  __TEXT.__oslogstring: 0x4639
-  __TEXT.__unwind_info: 0x848
+  __TEXT.__gcc_except_tab: 0x478
+  __TEXT.__cstring: 0x118b
+  __TEXT.__oslogstring: 0x47cf
+  __TEXT.__unwind_info: 0x858
   __DATA_CONST.__const: 0x138
   __DATA_CONST.__cfstring: 0xc0
   __DATA_CONST.__auth_got: 0x530

   - /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
-  Functions: 520
+  Functions: 524
   Symbols:   233
-  CStrings:  390
+  CStrings:  396
 
CStrings:
+ "ERROR AppleProResHW (0x%x): %d: %s(): GetDecodeChunkInfo failed (%d) for RAW\n"
+ "ERROR AppleProResHW (0x%x): %d: %s(): GetSubFrameSliceInfo failed (%d) for YCbCr\n"
+ "ERROR AppleProResHW (0x%x): %d: %s(): Slice data for subframe %d picture %d exceeds frameSize %u\n"
+ "ERROR AppleProResHW (0x%x): %d: %s(): number of subframes (%d) exceeds maximum limit\n"
+ "ERROR AppleProResHW: %d: %s(): failed to make subframe Id=%d\n"
+ "ProResDecoder_GetSubFramePictureSliceInfo"
```
