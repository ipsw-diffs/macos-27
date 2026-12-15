## CoreWiFi

> `/System/Library/PrivateFrameworks/CoreWiFi.framework/Versions/A/CoreWiFi`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`

```diff

-1046.3.0.0.0
-  __TEXT.__text: 0x464a20
+1048.2.0.0.0
+  __TEXT.__text: 0x4658a8
   __TEXT.__objc_methlist: 0x12a98
   __TEXT.__const: 0x9bf8
   __TEXT.__cstring: 0x2bede
   __TEXT.__oslogstring: 0x20d6c
-  __TEXT.__gcc_except_tab: 0x160c8
+  __TEXT.__gcc_except_tab: 0x160e0
   __TEXT.__dlopen_cstrs: 0x9cc
   __TEXT.__ustring: 0x4
   __TEXT.__swift5_typeref: 0x16b1

   __DATA_CONST.__objc_selrefs: 0x9368
   __DATA_CONST.__objc_protorefs: 0x88
   __DATA_CONST.__objc_superrefs: 0x3b8
-  __DATA_CONST.__objc_arraydata: 0x1e08
+  __DATA_CONST.__objc_arraydata: 0x1e10
   __DATA_CONST.__got: 0xaa0
   __AUTH_CONST.__const: 0x9478
-  __AUTH_CONST.__cfstring: 0x1d560
+  __AUTH_CONST.__cfstring: 0x1d580
   __AUTH_CONST.__objc_const: 0x18a10
   __AUTH_CONST.__objc_intobj: 0x3e70
   __AUTH_CONST.__objc_arrayobj: 0x4c8

   - /usr/lib/swift/libswiftos.dylib
   Functions: 11222
   Symbols:   22771
-  CStrings:  6882
+  CStrings:  6883
 
Functions:
~ -[CWFNetworkDenyListItem addDenyListState:reason:reasonData:] : 3256 -> 3448
~ -[CWFNetworkDenyListItem addDenyListStateHistory:state:reason:reasonData:] : 1604 -> 1636
~ -[CWFNetworkDenyListItem processDenyListedBSSForMetrics] : 1964 -> 2056
~ -[CWFNetworkDenyListItem processDenyListStateMetric:denyListRemove:denyListRemoveReason:] : 6180 -> 6460
~ -[CWFNetworkDenyList setNetworkDenyListInfo:forScanResult:] : 2864 -> 2900
~ -[CWFNetworkDenyList removeDenyListStateWithDenyListRemoveReason:] : 9908 -> 10560
~ -[CWFNetworkDenyList removeExpiredDenyListedState:] : 11376 -> 11776
~ -[CWFNetworkDenyList removeNetworkDenyListInfoWithReason:forScanResult:] : 11320 -> 12140
~ -[CWFNetworkDenyList processDenyListedBSSForMetrics:] : 2396 -> 2604
~ -[CWFNetworkDenyList removeAllDenyListEntriesWithNetworkName:] : 1916 -> 2020
~ -[CWFNetworkDenyList removeNetworkDenyListInfoForTrigger:forNetwork:] : 2720 -> 2772
~ -[CWFNetworkDenyList _meetsThresholds:count:forSSIDThresholds:BSSID:SSID:] : 1584 -> 1648
~ -[CWFNetworkDenyList denyListedNetworkSSIDs:] : 1788 -> 1840
~ _CWFIsWiFiLogRedactionDisabledByDefault : 128 -> 104
~ -[CWFAutoJoinManager __prepareKnownNetworksContext:] : 29052 -> 29072
~ -[CWFAutoJoinManager __tryMostRecentlyJoinedNetworkWithKnownNetworks:supportedChannels:context:error:] : 5540 -> 5612
~ -[CWFAutoJoinManager __matchAndJoinScanResults:allowPreAssociationScan:context:error:] : 39364 -> 39424
~ -[CWFAutoJoinManager __performScanWithChannelList:SSIDList:passive:dwellTime:maxCacheAge:cacheOnly:isPreAssociationScan:checkForKnownNetworks:context:error:] : 7732 -> 7728
~ -[CWFAutoJoinManager __perform6GHzFollowupDiscoveryWithScanResults:SSIDList:dwellTime:context:error:] : 15292 -> 15364
~ ___81-[CWFXPCRequestProxy __updateCurrentKnownBSSWithIPConfigurationForInterfaceName:]_block_invoke.643 : 1076 -> 1148
~ -[CWFXPCRequestProxy __getNetworkManagedByMDM:] : 2040 -> 2112
~ -[CWFWiFiUserAgent __updateKeychainPassword:network:] : 3060 -> 3240
~ -[CWFWiFiUserAgent __receivedNearbySyncableNetwork:] : 3832 -> 3868
~ ___43-[CWFWiFiUserAgent __setupCloudSyncManager]_block_invoke_2 : 1472 -> 1544
~ ___43-[CWFWiFiUserAgent __setupCloudSyncManager]_block_invoke.76 : 1264 -> 1336
~ ___43-[CWFWiFiUserAgent __setupCloudSyncManager]_block_invoke.77 : 800 -> 836
CStrings:
+ "vrad"
```
