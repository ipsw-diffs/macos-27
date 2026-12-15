## libcoretls.dylib

> `/usr/lib/libcoretls.dylib`

```diff

-189.40.2.0.0
-  __TEXT.__text: 0x11e68
+189.80.7.0.0
+  __TEXT.__text: 0x11eec
   __TEXT.__const: 0x308
-  __TEXT.__cstring: 0x3f8c
+  __TEXT.__cstring: 0x3fe6
   __TEXT.__dlopen_cstrs: 0x58
-  __TEXT.__unwind_info: 0x580
+  __TEXT.__unwind_info: 0x588
   __TEXT.__auth_stubs: 0x0
   __DATA_CONST.__const: 0x910
   __DATA_CONST.__got: 0x0

   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
-  Functions: 369
-  Symbols:   525
-  CStrings:  506
+  Functions: 370
+  Symbols:   526
+  CStrings:  508
 
Symbols:
+ _SSLSessionDataCheck
Functions:
~ _tls_handshake_set_ciphersuites_internal : 276 -> 280
~ _tls_handshake_set_curves : 196 -> 200
~ _tls_handshake_set_sigalgs : 216 -> 220
~ _SSLProcessServerHello : 576 -> 624
~ _SSLClientValidateSessionDataBefore : 144 -> 124
~ _SSLInstallSessionFromData : 292 -> 248
~ _tls_handshake_set_ocsp_responder_id_list : 56 -> 60
~ _tls_handshake_set_sct_list : 56 -> 60
+ _SSLSessionDataCheck
~ _SSLProcessKeyExchange : 1232 -> 1228
~ _SSLDecodeDHKeyParams : 320 -> 336
~ _SSLProcessServerHelloExtensions : 996 -> 1000
~ _SSLProcessClientHello : 1152 -> 1200
~ _SSLServerValidateSessionData : 256 -> 212
~ _SSLEncodeKeyExchange.cold.1 : 276 -> 280
CStrings:
+ "SSLProcessClientHello: sessionIDLen too big\n"
+ "SSLProcessServerHello: sessionIDLen too big\n"
```
