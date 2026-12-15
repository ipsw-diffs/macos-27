## WiFiPolicy

> `/System/Library/PrivateFrameworks/WiFiPolicy.framework/Versions/A/WiFiPolicy`

```diff

-1080.4.0.0.0
-  __TEXT.__text: 0xdefe4
-  __TEXT.__objc_methlist: 0x137f0
+1082.1.0.0.0
+  __TEXT.__text: 0xdf3fc
+  __TEXT.__objc_methlist: 0x13800
   __TEXT.__const: 0x7c0
-  __TEXT.__cstring: 0x23aeb
+  __TEXT.__cstring: 0x23abb
   __TEXT.__oslogstring: 0x4026
-  __TEXT.__gcc_except_tab: 0x1754
+  __TEXT.__gcc_except_tab: 0x1758
   __TEXT.__dlopen_cstrs: 0x52
   __TEXT.__constg_swiftt: 0x158
   __TEXT.__swift5_typeref: 0x6a

   __TEXT.__swift5_fieldmd: 0xa8
   __TEXT.__swift5_types: 0xc
   __TEXT.__swift5_capture: 0x24
-  __TEXT.__unwind_info: 0x3068
+  __TEXT.__unwind_info: 0x3070
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_protolist: 0x110
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x8
-  __DATA_CONST.__objc_selrefs: 0xac48
+  __DATA_CONST.__objc_selrefs: 0xac60
   __DATA_CONST.__objc_protorefs: 0x28
   __DATA_CONST.__objc_superrefs: 0x4c0
   __DATA_CONST.__objc_arraydata: 0x1548
-  __DATA_CONST.__got: 0xb40
+  __DATA_CONST.__got: 0xb48
   __AUTH_CONST.__const: 0x2118
-  __AUTH_CONST.__cfstring: 0x1fd80
+  __AUTH_CONST.__cfstring: 0x1fda0
   __AUTH_CONST.__objc_const: 0x25278
   __AUTH_CONST.__weak_auth_got: 0x10
   __AUTH_CONST.__objc_intobj: 0x1a58

   __AUTH.__objc_data: 0x5c8
   __DATA.__objc_ivar: 0x2514
   __DATA.__data: 0x1c38
-  __DATA.__bss: 0x48
+  __DATA.__bss: 0x49
   __DATA_DIRTY.__objc_data: 0x34d8
   __DATA_DIRTY.__data: 0x150
   __DATA_DIRTY.__bss: 0x338

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 7076
-  Symbols:   15269
-  CStrings:  5070
+  Functions: 7077
+  Symbols:   15275
+  CStrings:  5071
 
Symbols:
+ +[WiFiUsagePrivacyFilter redactPrivacySensitiveData]
+ _OBJC_CLASS_$_CWFInterface
+ __isSeedInstall
+ _objc_msgSend$logRedactionDisabled
+ _objc_msgSend$redactPrivacySensitiveData
+ _objc_msgSend$redactedForWiFi
Functions:
~ -[WiFiUsageLinkSession performLinkTestFor:isTriggeredByFault:] : 1008 -> 976
~ ___42+[TBTileMO removeTilesUsingPredicate:moc:]_block_invoke : 360 -> 388
~ -[TBCoreDataSource cacheFetchResponse:completionHandler:] : 3408 -> 3652
~ ___48+[TBNetworkMO removeNetworksUsingPredicate:moc:]_block_invoke : 164 -> 192
~ -[WFMeasure initWithType:andReason:prevTestedOptions:prevTestedTrafficClass:andInterfaceName:] : 1608 -> 1620
~ -[WiFi3BarsNetwork initWithNetwork:] : 892 -> 944
~ -[WiFi3BarsNetwork containsAccessPointMatchingBSSIDs:] : 148 -> 168
~ -[WiFiUsageSession _generateState] : 1032 -> 1012
~ -[WFBlacklistEngine removeBlacklistedStateWithUnblacklistType:] : 3052 -> 3128
~ -[WFBlacklistEngine removeExpiredBlacklistedState:] : 2956 -> 3104
~ -[WFBlacklistEngine clearTriggerForNetworkWithUnblacklistReason:reason:] : 3076 -> 3096
~ -[WFBlacklistEngine networkRemovedForSsid:] : 1084 -> 1132
~ -[WFBlacklistEngine _meetsThresholds:count:perSsid:bssid:ssid:] : 752 -> 776
~ -[WFBlacklistEngine retrieveBlacklistedNetworkSsids:] : 764 -> 792
~ -[WFBlackListNode addBlacklistedStateHistory:state:reason:reasonData:] : 568 -> 592
~ -[WiFiUsageRealTimeCoexSession setSteeringRequest:preferredChannel:preferredBand:preferredSSID:targetSSIDDiffersFromCurrent:preferredBSS:ssidIsSplit:transitionCandidates:] : 524 -> 584
~ -[WiFiUsageLQMWindowAnalysis _generateState] : 1700 -> 1884
~ +[WiFiUsagePrivacyFilter initialize] : 40 -> 52
~ +[WiFiUsagePrivacyFilter isInternalOrSeedInstall] : 12 -> 28
+ +[WiFiUsagePrivacyFilter redactPrivacySensitiveData]
CStrings:
+ "%s: %ld results for tile[%ld] (key: %@) available"
+ "%s: saving empty tile (key: %@)"
+ "<redacted>"
+ "redactedForWiFi"
- "%s Rejected due to [WiFiUsagePrivacyFilter isInternalInstall]\n"
- "%s: %ld results for tile[%ld] (key: %ld) available"
- "%s: saving empty tile (key: %ld)"
```
