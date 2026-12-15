## com.apple.kext.CoreTrust

> `com.apple.kext.CoreTrust`

```diff

-207.60.2.0.0
+207.80.3.0.0
   __TEXT.__const: 0x8f18
-  __TEXT_EXEC.__text: 0xae18
-  __TEXT_EXEC.__auth_stubs: 0x220
+  __TEXT_EXEC.__text: 0xae94
+  __TEXT_EXEC.__auth_stubs: 0x230
   __DATA.__data: 0xd8
   __DATA.__common: 0x10
   __DATA_CONST.__const: 0x42e0
-  __DATA_CONST.__auth_got: 0x110
+  __DATA_CONST.__auth_got: 0x118
   __DATA_CONST.__got: 0x8
   __DATA_CONST.__auth_ptr: 0x10
   Functions: 139
-  Symbols:   565
+  Symbols:   566
   CStrings:  0
 
Symbols:
+ _memcpy
Functions:
~ _CTEvaluateBAASystem : 76 -> 84
~ _CTEvaluateBAASystemWithId : 168 -> 176
~ _CTEvaluateBAASystemTestRoot : 160 -> 168
~ _CTEvaluateBAAUser : 168 -> 176
~ _CTEvaluateBAAUserTestRoot : 160 -> 168
~ _CTEvaluateBAASepApp : 160 -> 168
~ _CTEvaluateBAAAccessory : 160 -> 168
~ _CMSParseImplicitCertificateSet : 792 -> 736
~ _CTEvaluateCertsForPolicy : 840 -> 888
~ _CTEvaluateSatori : 72 -> 80
~ _CTEvaluateSEK : 212 -> 228
~ _CTEvaluateICDPFederation : 240 -> 248
~ _CTGetSKIDAmfiCMS : 672 -> 692
~ _CTImg4VerifyChain : 576 -> 584
~ _X509ChainCheckPathWithOptions : 1472 -> 1488
```
