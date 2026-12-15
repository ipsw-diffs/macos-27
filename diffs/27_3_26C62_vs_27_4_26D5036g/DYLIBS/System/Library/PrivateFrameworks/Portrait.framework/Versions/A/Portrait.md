## Portrait

> `/System/Library/PrivateFrameworks/Portrait.framework/Versions/A/Portrait`

```diff

-560.60.5.0.0
+560.80.4.0.0
   __TEXT.__text: 0x90a78
   __TEXT.__delay_helper: 0x264
   __TEXT.__objc_methlist: 0x8d3c
-  __TEXT.__const: 0x20af8
+  __TEXT.__const: 0x20ae8
   __TEXT.__cstring: 0x4ea7
   __TEXT.__oslogstring: 0x5661
   __TEXT.__gcc_except_tab: 0x1b7c
Symbols:
+ -[PTEffectPersonSegmentation initWithMetalContext:colorSize:prewarmOnly:asyncInitQueue:sharedResources:]
+ _OBJC_IVAR_$_PTEffectPersonSegmentation._msrColorResize
+ _objc_msgSend$initWithMetalContext:colorSize:prewarmOnly:asyncInitQueue:sharedResources:
+ _objc_msgSend$initWithMetalContext:inputSize:targetSize:rotateTargetPixelBuffer:compressedIntermediates:sRGB:filterType:
- -[PTEffectPersonSegmentation initWithMetalContext:colorSize:msrColorPyramid:prewarmOnly:asyncInitQueue:sharedResources:]
- _OBJC_IVAR_$_PTEffectPersonSegmentation._msrColorPyramid
- _objc_msgSend$initWithMetalContext:colorSize:msrColorPyramid:prewarmOnly:asyncInitQueue:sharedResources:
- _objc_msgSend$setFilterType:
Functions:
~ -[PTRaytracingV5001 initWithMetalContext:colorSize:tileSize:tileExtend:disparitySize:debugRendering:verbose:options:quality:] : 3512 -> 3520
~ -[PTRaytracingV6001 initWithMetalContext:colorSize:tileSize:tileExtend:disparitySize:debugRendering:verbose:options:quality:] : 3512 -> 3520
~ ___122-[PTEffectRenderer initWithDescriptor:metalContext:depthPrioritization:humanDetections:prevTemporalState:sharedResources:]_block_invoke : 224 -> 208
```
