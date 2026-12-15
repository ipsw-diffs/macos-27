## CinematicUtil

> `/System/Library/PrivateFrameworks/CinematicUtil.framework/Versions/A/CinematicUtil`

```diff

-560.60.5.0.0
-  __TEXT.__text: 0x13028
-  __TEXT.__objc_methlist: 0x130c
-  __TEXT.__const: 0x550
-  __TEXT.__oslogstring: 0xccd
-  __TEXT.__cstring: 0xc9e
+560.80.4.0.0
+  __TEXT.__text: 0x13e04
+  __TEXT.__objc_methlist: 0x13a4
+  __TEXT.__const: 0x560
+  __TEXT.__oslogstring: 0xeb0
+  __TEXT.__cstring: 0xc19
   __TEXT.__gcc_except_tab: 0x130
-  __TEXT.__unwind_info: 0x6a8
+  __TEXT.__unwind_info: 0x6e8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
   __DATA_CONST.__const: 0x28
-  __DATA_CONST.__objc_classlist: 0xd0
+  __DATA_CONST.__objc_classlist: 0xd8
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x38
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xf00
-  __DATA_CONST.__objc_superrefs: 0xa8
+  __DATA_CONST.__objc_selrefs: 0xf48
+  __DATA_CONST.__objc_superrefs: 0xb0
   __DATA_CONST.__got: 0x308
   __AUTH_CONST.__const: 0xd0
   __AUTH_CONST.__cfstring: 0xac0
-  __AUTH_CONST.__objc_const: 0x2f00
+  __AUTH_CONST.__objc_const: 0x3010
   __AUTH_CONST.__objc_doubleobj: 0x10
   __AUTH_CONST.__objc_intobj: 0x48
   __AUTH_CONST.__auth_got: 0x0
-  __AUTH.__objc_data: 0xf0
-  __DATA.__objc_ivar: 0x25c
+  __AUTH.__objc_data: 0x140
+  __DATA.__objc_ivar: 0x260
   __DATA.__data: 0x180
   __DATA.__bss: 0x18
   __DATA_DIRTY.__objc_data: 0x730

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 464
-  Symbols:   1218
-  CStrings:  236
+  Functions: 481
+  Symbols:   1248
+  CStrings:  245
 
Symbols:
+ -[CNUMSRResize downsampleToLayer:source:]
+ -[CNUMSRResize initWithMetalContext:inputSize:targetSize:rotateTargetPixelBuffer:compressedIntermediates:sRGB:filterType:]
+ -[CNUMSRResize transform:crop:rotationDegree:toDest:synchronous:controller:]
+ -[CNUMSRResizeAdditionalOutput msrController]
+ -[CNUMSRResizeAdditionalOutput setMsrController:]
+ -[CNUMSRResizePyramidLevel .cxx_destruct]
+ -[CNUMSRResizePyramidLevel dealloc]
+ -[CNUMSRResizePyramidLevel initWithWidth:height:pixelFormat:colorSpace:metalDevice:]
+ -[CNUMSRResizePyramidLevel msrController]
+ -[CNUMSRResizePyramidLevel pixelBuffer]
+ -[CNUMSRResizePyramidLevel rotated]
+ -[CNUMSRResizePyramidLevel setMsrController:]
+ -[CNUMSRResizePyramidLevel setRotated:]
+ -[CNUMSRResizePyramidLevel texture]
+ _CNUMSRExceedsMaxScale
+ _OBJC_CLASS_$_CNUMSRResizePyramidLevel
+ _OBJC_IVAR_$_CNUMSRResize._pyramidLevels
+ _OBJC_IVAR_$_CNUMSRResizeAdditionalOutput._msrController
+ _OBJC_IVAR_$_CNUMSRResizePyramidLevel._msrController
+ _OBJC_IVAR_$_CNUMSRResizePyramidLevel._pixelBuffer
+ _OBJC_IVAR_$_CNUMSRResizePyramidLevel._rotated
+ _OBJC_IVAR_$_CNUMSRResizePyramidLevel._texture
+ _OBJC_METACLASS_$_CNUMSRResizePyramidLevel
+ __OBJC_$_INSTANCE_METHODS_CNUMSRResizePyramidLevel
+ __OBJC_$_INSTANCE_VARIABLES_CNUMSRResizePyramidLevel
+ __OBJC_$_PROP_LIST_CNUMSRResizePyramidLevel
+ __OBJC_CLASS_RO_$_CNUMSRResizePyramidLevel
+ __OBJC_METACLASS_RO_$_CNUMSRResizePyramidLevel
+ _objc_msgSend$arrayWithCapacity:
+ _objc_msgSend$downsampleToLayer:source:
+ _objc_msgSend$initWithMetalContext:inputSize:targetSize:rotateTargetPixelBuffer:compressedIntermediates:sRGB:filterType:
+ _objc_msgSend$initWithWidth:height:pixelFormat:colorSpace:metalDevice:
+ _objc_msgSend$msrController
+ _objc_msgSend$pixelBuffer
+ _objc_msgSend$reverseObjectEnumerator
+ _objc_msgSend$rotated
+ _objc_msgSend$setCustomFilter:alignment:sourceWidth:sourceHeight:destinationWidth:destinationHeight:luma_param:chroma_param:
+ _objc_msgSend$setMsrController:
+ _objc_msgSend$setRotated:
+ _objc_msgSend$texture
+ _objc_msgSend$transform:crop:rotationDegree:toDest:synchronous:controller:
- -[CNUMSRResize downsampleToLayer:source:dest:]
- -[CNUMSRResize setFilterType:]
- _OBJC_IVAR_$_CNUMSRResize._allocatedIOSurfaces
- _OBJC_IVAR_$_CNUMSRResize._outputIOSurface
- _OBJC_IVAR_$_CNUMSRResize._outputPixelbuffer
- _OBJC_IVAR_$_CNUMSRResize._pyramidRGBA
- _OBJC_IVAR_$_CNUMSRResize._rotateTargetPixelBuffer
- _PTIOSurfaceSetColorSpace
- ___assert_rtn
- _objc_msgSend$downsampleToLayer:source:dest:
- _objc_msgSend$transform:crop:rotationDegree:toDest:synchronous:
CStrings:
+ "\""
+ "Assertion failed %s %i"
+ "CNUMSRResizeAdditionalOutput init failed"
+ "Crop unsupported for Lanczos. Will try to transform anyway."
+ "FigM2MController init failed for additional output"
+ "Input size %zux%zu needs more than %.0fx MSR scaling (pyramid set up for %lux%lu)"
+ "Invalid additional output source %i"
+ "MSR setCustomFilter failed for additional output %i"
+ "MSR setCustomFilter failed for pyramid level %i: %i. Fallback to default coefficients."
+ "Unsupported input size %zux%zu, expected %lux%lu. Will try to downsample anyway."
+ "_texture"
+ "level"
+ "level.msrController"
+ "status"
- "-[CNUMSRResize initWithMetalContext:inputSize:targetSize:rotateTargetPixelBuffer:compressedIntermediates:sRGB:]"
- "CNUMSRResize.m"
- "IOSurface not found. Rotation"
- "_allocatedIOSurfaces < MAX_DOWNSAMPLING_STEPS"
- "tex"
```
