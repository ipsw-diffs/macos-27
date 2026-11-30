## com.apple.iokit.IOMobileGraphicsFamily-DCP

> `com.apple.iokit.IOMobileGraphicsFamily-DCP`

```diff

-700.51.12.0.0
-  __TEXT.__cstring: 0x58ba
+700.51.12.7.0
+  __TEXT.__cstring: 0x5987
   __TEXT.__const: 0x3588
-  __TEXT_EXEC.__text: 0x2c394
-  __TEXT_EXEC.__auth_stubs: 0xf20
+  __TEXT_EXEC.__text: 0x2c5f0
+  __TEXT_EXEC.__auth_stubs: 0xf40
   __DATA.__data: 0xe8
   __DATA.__common: 0x2720
   __DATA.__bss: 0x38

   __DATA_CONST.__const: 0x2d90
   __DATA_CONST.__kalloc_type: 0x8c0
   __DATA_CONST.__kalloc_var: 0x2d0
-  __DATA_CONST.__auth_got: 0x790
+  __DATA_CONST.__auth_got: 0x7a0
   __DATA_CONST.__got: 0x130
   __DATA_CONST.__auth_ptr: 0x8
-  Functions: 804
-  Symbols:   1434
-  CStrings:  519
+  Functions: 805
+  Symbols:   1437
+  CStrings:  522
 
Symbols:
+ __Z19iomfb_blit_rect_oobI9IOMFBRect9IOSurfaceEbRKT_PT0_
+ __ZNK9IOSurface14getBytesPerRowEv
+ __ZNK9IOSurface18getBytesPerElementEv
Functions:
~ __ZN21IOMobileFramebufferAP21swap_submit_with_tagsEP12IOMFBSwapRecP12IOUserClientjPj : 6128 -> 6444
+ __Z19iomfb_blit_rect_oobI9IOMFBRect9IOSurfaceEbRKT_PT0_
CStrings:
+ "\"IOMFB: swap %u blit[%u] rect out of surface bounds\" @%s:%d"
+ "swap %u blit[%u] rect out of bounds, rejecting: src surf %u [%d %d %d %d] dst [%d %d %d %d]"
+ "swap %u blit[%u] src surface %u not found, rejecting"
```
