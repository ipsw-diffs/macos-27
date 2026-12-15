## Portrait

> `/System/iOSSupport/System/Library/PrivateFrameworks/Portrait.framework/Versions/A/Portrait`

```diff

-560.60.5.0.0
-  __TEXT.__text: 0x959f4
+560.80.4.0.0
+  __TEXT.__text: 0x959ec
   __TEXT.__delay_helper: 0x264
   __TEXT.__objc_methlist: 0x9ba4
   __TEXT.__const: 0x20b10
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
~ -[PTRaytracingV5001 initWithMetalContext:colorSize:tileSize:tileExtend:disparitySize:debugRendering:verbose:options:quality:] : 3356 -> 3364
~ -[PTEffectPersonSegmentation initWithMetalContext:colorSize:msrColorPyramid:prewarmOnly:asyncInitQueue:sharedResources:] -> -[PTEffectPersonSegmentation initWithMetalContext:colorSize:prewarmOnly:asyncInitQueue:sharedResources:] : 1172 -> 1160
~ ___122-[PTEffectRenderer initWithDescriptor:metalContext:depthPrioritization:humanDetections:prevTemporalState:sharedResources:]_block_invoke : 224 -> 212
~ -[PTRaytracingV6001 initWithMetalContext:colorSize:tileSize:tileExtend:disparitySize:debugRendering:verbose:options:quality:] : 3356 -> 3364
```
