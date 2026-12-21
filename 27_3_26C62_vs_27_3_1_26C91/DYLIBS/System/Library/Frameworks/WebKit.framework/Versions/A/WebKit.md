## WebKit

> `/System/Library/Frameworks/WebKit.framework/Versions/A/WebKit`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`

```diff

-626.1.17.11.6
-  __TEXT.__text: 0x1659724
+626.1.17.11.7
+  __TEXT.__text: 0x16599cc
   __TEXT.__objc_methlist: 0x16140
   __TEXT.__dlsym_cstr: 0x69a
   __TEXT.__getClass_cstr: 0xc82
   __TEXT.__const: 0xcc24
-  __TEXT.__gcc_except_tab: 0x82ee8
+  __TEXT.__gcc_except_tab: 0x82f30
   __TEXT.__cstring: 0xf8d2c
   __TEXT.__swift5_typeref: 0x2582
   __TEXT.__constg_swiftt: 0x25e8

   __AUTH.__thread_bss: 0x20
   __DATA.__objc_ivar: 0xb64
   __DATA.__data: 0x3cdc
-  __DATA.__common: 0x1778
+  __DATA.__common: 0x1790
   __DATA.__bss: 0x4e20
   __DATA_DIRTY.__objc_ivar: 0x26c
   __DATA_DIRTY.__objc_data: 0x1a40
   __DATA_DIRTY.__data: 0x52a0
-  __DATA_DIRTY.__bss: 0x1e10
+  __DATA_DIRTY.__bss: 0x1df0
   __DATA_DIRTY.__common: 0x3378
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/ApplicationServices.framework/Versions/A/ApplicationServices

   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
   Functions: 78394
-  Symbols:   114062
+  Symbols:   114065
   CStrings:  18894
 
Symbols:
+ __ZGVZN6WebKit14NetworkProcess9singletonEvE14networkProcess
+ __ZN6WebKit14NetworkProcess9s_heapRefE
+ __ZN6WebKit29setNWParametersTrackerOptionsEPU27objcproto16OS_nw_parameters8NSObjectbbbNS_5IsRTCE
+ __ZZN6WebKit14NetworkProcess9singletonEvE14networkProcess
- __ZN6WebKit29setNWParametersTrackerOptionsEPU27objcproto16OS_nw_parameters8NSObjectbbb
Functions:
~ __ZN6WebKit29setNWParametersTrackerOptionsEPU27objcproto16OS_nw_parameters8NSObjectbbb -> __ZN6WebKit29setNWParametersTrackerOptionsEPU27objcproto16OS_nw_parameters8NSObjectbbbNS_5IsRTCE : 92 -> 96
~ __ZN6WebKitL18createNWConnectionERNS_18NetworkRTCProviderEPKcS3_bRKN3WTF6StringENS_22RTCSocketCreationFlagsERKN7WebCore17RegistrableDomainE : 388 -> 392
~ __ZN6WebKit35NetworkRTCUDPSocketCocoaConnections19configureParametersEPU27objcproto16OS_nw_parameters8NSObject15nw_ip_version_t : 340 -> 344
~ __ZN6WebKit23NetworkTransportSession6createERNS_29NetworkConnectionToWebProcessEN3WTF23ObjectIdentifierGenericINS_33WebTransportSessionIdentifierTypeENS3_38ObjectIdentifierThreadSafeAccessTraitsEEEONS3_3URLEON7WebCore19WebTransportOptionsEONS3_6VectorINS3_12KeyValuePairINS3_6StringESF_EELm0ENS3_15CrashOnOverflowELm16ENS3_10FastMallocEEEONS4_INS_26WebPageProxyIdentifierTypeENS3_38ObjectIdentifierMainThreadAccessTraitsEEEONSA_12ClientOriginE : 4556 -> 5224
~ __ZN6WebKit14NetworkProcess15operatorNewSlowEm : 16 -> 12
~ __ZN6WebKit14NetworkProcess9singletonEv : 112 -> 116
CStrings:
+ "22626.1.17.11.7"
- "22626.1.17.11.6"
```
