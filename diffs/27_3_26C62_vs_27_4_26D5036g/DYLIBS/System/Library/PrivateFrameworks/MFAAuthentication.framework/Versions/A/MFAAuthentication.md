## MFAAuthentication

> `/System/Library/PrivateFrameworks/MFAAuthentication.framework/Versions/A/MFAAuthentication`

```diff

-1219.60.11.0.0
-  __TEXT.__text: 0x29efc
+1219.80.7.0.0
+  __TEXT.__text: 0x2a06c
   __TEXT.__objc_methlist: 0x4dc
-  __TEXT.__const: 0x68b33
-  __TEXT.__cstring: 0x198c
+  __TEXT.__const: 0x68b43
+  __TEXT.__cstring: 0x1993
   __TEXT.__oslogstring: 0x4e3a
   __TEXT.__gcc_except_tab: 0x22c
   __TEXT.__ustring: 0xa

   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x520
+  __DATA_CONST.__objc_selrefs: 0x530
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x18
   __DATA_CONST.__objc_arraydata: 0x60
   __DATA_CONST.__got: 0x200
   __AUTH_CONST.__const: 0x810
-  __AUTH_CONST.__cfstring: 0x1920
+  __AUTH_CONST.__cfstring: 0x1940
   __AUTH_CONST.__objc_const: 0x648
   __AUTH_CONST.__objc_intobj: 0xc0
   __AUTH_CONST.__objc_dictobj: 0x28

   __AUTH.__objc_data: 0x50
   __DATA.__objc_ivar: 0x10
   __DATA.__data: 0x60
-  __DATA.__bss: 0x90
+  __DATA.__bss: 0x98
   __DATA_DIRTY.__objc_data: 0xf0
   __DATA_DIRTY.__data: 0xc8
   __DATA_DIRTY.__bss: 0x228

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 795
-  Symbols:   1972
-  CStrings:  693
+  Functions: 796
+  Symbols:   1976
+  CStrings:  694
 
Symbols:
+ _DailyNSUUIDFromString
+ _objc_msgSend$initWithUUIDBytes:
+ _objc_msgSend$stringWithFormat:
+ _systemInfo_isDeveloperBuild.developerBuild
Functions:
+ _DailyNSUUIDFromString
~ _systemInfo_isDeveloperBuild : 52 -> 56
~ ___systemInfo_isDeveloperBuild_block_invoke : 4 -> 16
~ _CTEvaluateCertsForPolicy : 732 -> 780
~ _CTEvaluateSatori : 68 -> 76
~ _CTEvaluateAcrt : 72 -> 80
~ _CTEvaluateUcrt : 72 -> 80
~ _CTEvaluateUcrtTestRoot : 64 -> 72
~ _CTEvaluateAppleSSLWithOptionalTemporalCheck : 380 -> 304
~ _CTEvaluateKeyTransparency : 472 -> 420
~ _CTEvaluateSEK : 208 -> 224
~ _CTEvaluateICDPFederation : 236 -> 244
~ _CTEvaluateVLTileSigning : 68 -> 76
~ _X509ChainCheckPathWithOptions : 1584 -> 1596
CStrings:
+ "%@|%ld"
```
