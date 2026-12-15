## CoreWLAN

> `/System/Library/Frameworks/CoreWLAN.framework/Versions/A/CoreWLAN`

```diff

-2066.18.0.0.0
-  __TEXT.__text: 0x56fa4
+2070.1.0.0.0
+  __TEXT.__text: 0x57000
   __TEXT.__objc_methlist: 0x4ed4
   __TEXT.__const: 0x2c8
-  __TEXT.__cstring: 0x9f10
+  __TEXT.__cstring: 0x9f20
   __TEXT.__gcc_except_tab: 0xe1c
   __TEXT.__oslogstring: 0xa5
   __TEXT.__unwind_info: 0x2070

   __DATA_CONST.__objc_superrefs: 0x188
   __DATA_CONST.__got: 0x468
   __AUTH_CONST.__const: 0xe50
-  __AUTH_CONST.__cfstring: 0x5fe0
+  __AUTH_CONST.__cfstring: 0x6000
   __AUTH_CONST.__objc_const: 0x6d78
   __AUTH_CONST.__objc_intobj: 0x5e8
   __AUTH_CONST.__auth_got: 0x7d0

   - /usr/lib/libobjc.A.dylib
   Functions: 2207
   Symbols:   4603
-  CStrings:  1250
+  CStrings:  1251
 
Functions:
~ _wps_start : 616 -> 652
~ -[CWNetwork description] : 256 -> 260
~ -[CWInterface(Private) __securityTypeWithLastNetworkJoined:] : 1044 -> 1060
~ -[CWInterface(Private) __scanForLoginWindowModeEnterpriseNetworkWithEAPProfile:error:] : 1000 -> 1032
~ -[CWTrimmedNetwork description] : 304 -> 308
CStrings:
+ "<%s[%d]> %s: WPS failed for '%@' (%d)\n"
+ "<%s[%d]> %s: WPS succeeded for '%@'\n"
+ "<non-UTF8 SSID>"
- "<%s[%d]> %s: WPS failed for '%s' (%d)\n"
- "<%s[%d]> %s: WPS succeeded for '%s'\n"
```
