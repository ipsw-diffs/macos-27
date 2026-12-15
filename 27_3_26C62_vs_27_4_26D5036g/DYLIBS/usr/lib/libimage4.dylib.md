## libimage4.dylib

> `/usr/lib/libimage4.dylib`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`

```diff

 374.0.0.0.0
-  __TEXT.__text: 0x2b8e4
+  __TEXT.__text: 0x2b8e8
   __TEXT.__const: 0x1f580
   __TEXT.__cstring: 0x6a40
   __TEXT.__oslogstring: 0x7e
Functions:
~ _CTImg4VerifyChain : 572 -> 580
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
+ "@(#)VERSION:Darwin Image4 Library Version 7.0.0: Thu Dec  3 18:15:20 PST 2026; root:AppleImage4_libraries-374~10932/libimage4/RELEASE_ARM64E"
+ "Darwin Image4 Library Version 7.0.0: Thu Dec  3 18:15:20 PST 2026; root:AppleImage4_libraries-374~10932/libimage4/RELEASE_ARM64E"
- "@(#)VERSION:Darwin Image4 Library Version 7.0.0: Sat Nov 14 16:43:35 PST 2026; root:AppleImage4_libraries-374~10741/libimage4/RELEASE_ARM64E"
- "Darwin Image4 Library Version 7.0.0: Sat Nov 14 16:43:35 PST 2026; root:AppleImage4_libraries-374~10741/libimage4/RELEASE_ARM64E"
```
