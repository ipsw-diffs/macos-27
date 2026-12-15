## libcurl.4.dylib

> `/usr/lib/libcurl.4.dylib`

```diff

-168.61.1.0.0
-  __TEXT.__text: 0x7d3c4
+168.80.3.0.0
+  __TEXT.__text: 0x7d3cc
   __TEXT.__const: 0x19d0
   __TEXT.__cstring: 0x120d2
   __TEXT.__unwind_info: 0x1938

   __DATA_CONST.__got: 0x0
   __AUTH_CONST.__const: 0x1b50
   __AUTH_CONST.__cfstring: 0x60
-  __AUTH_CONST.__auth_got: 0xef0
+  __AUTH_CONST.__auth_got: 0xf00
   __AUTH.__data: 0x730
   __DATA.__data: 0x198
   __DATA.__common: 0x20

   - /usr/lib/libssl.48.dylib
   - /usr/lib/libz.1.dylib
   Functions: 1719
-  Symbols:   2393
+  Symbols:   2395
   CStrings:  3039
 
Symbols:
+ _ERR_pop_to_mark
+ _ERR_set_mark
Functions:
~ _Curl_ssl_setup_x509_store : 1696 -> 1704
```
