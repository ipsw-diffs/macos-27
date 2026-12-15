## com.apple.iokit.IO80211Family

> `com.apple.iokit.IO80211Family`

```diff

-1590.5.0.0.0
+1592.2.0.0.0
   __TEXT.__os_log: 0x9e90
   __TEXT.__const: 0x2bec0
-  __TEXT.__cstring: 0x99c56
-  __TEXT_EXEC.__text: 0x272630
+  __TEXT.__cstring: 0x99fba
+  __TEXT_EXEC.__text: 0x274938
   __TEXT_EXEC.__auth_stubs: 0x1430
   __DATA.__data: 0x5ee0
   __DATA.__common: 0x50d0

   __DATA_CONST.__auth_got: 0xa18
   __DATA_CONST.__got: 0x150
   __DATA_CONST.__auth_ptr: 0x20
-  Functions: 13173
-  Symbols:   17188
-  CStrings:  14956
+  Functions: 13180
+  Symbols:   17194
+  CStrings:  14968
 
Symbols:
+ __Z25_macAddressEqualAndRetainP8OSObjectP22IO80211QueueDescriptorPvP13mapExtraParam
+ __Z31_macAddressEqualAndLruAndRetainP8OSObjectP22IO80211QueueDescriptorPvP13mapExtraParam
+ __ZL19_peerEqualAndRemoveP8OSObjectP22IO80211QueueDescriptorPvP13mapExtraParam
+ __ZL20_collectRetainedPeerP8OSObjectP22IO80211QueueDescriptorPvP13mapExtraParam
+ __ZN18IO80211PeerManager13snapshotPeersEv
+ __ZN22IO80211AWDLPeerManager24clearRoamChannelSequenceE20roamSeqClearReason_t
+ __ZN22IO80211AWDLPeerManager32isEligibleForRoamChannelSequenceEv
+ __ZN23IO80211PeerCacheManager20lockFwCachedPeerListEv
+ __ZN23IO80211PeerCacheManager22unlockFwCachedPeerListEv
+ __ZZN18IO80211PeerManager17initWithInterfaceEP23IO80211VirtualInterfaceP23IO80211SkywalkInterfaceE21kalloc_type_view_1200
+ __ZZN18IO80211PeerManager4freeEvE21kalloc_type_view_1909
+ __ZZN21IO80211RangingManager13rangingResultEP25apple80211_ranging_peer_tE21kalloc_type_view_1615
+ __ZZN21IO80211RangingManager19freePeerNodeTimeoutEP8OSObjectP18IO80211TimerSourceE21kalloc_type_view_1398
+ __ZZN21IO80211RangingManager19freePeerNodeTimeoutEP8OSObjectP18IO80211TimerSourceE21kalloc_type_view_1405
+ __ZZN21IO80211RangingManager19freePeerNodeTimeoutEP8OSObjectP18IO80211TimerSourceE21kalloc_type_view_1408
+ __ZZN22IO80211AWDLPeerManager10growAFRingEvE22kalloc_type_view_19495
+ __ZZN22IO80211AWDLPeerManager10growAFRingEvE22kalloc_type_view_19507
+ __ZZN22IO80211AWDLPeerManager12shrinkAFRingEvE22kalloc_type_view_19531
+ __ZZN22IO80211AWDLPeerManager12shrinkAFRingEvE22kalloc_type_view_19543
+ __ZZN22IO80211AWDLPeerManager13freeResourcesEvE21kalloc_type_view_2670
+ __ZZN22IO80211AWDLPeerManager17initWithInterfaceEP23IO80211VirtualInterfaceP10ether_addrE21kalloc_type_view_2137
+ __ZZN22IO80211AWDLPeerManager17initWithInterfaceEP23IO80211VirtualInterfaceP10ether_addrE21kalloc_type_view_2624
+ __ZZN22IO80211AWDLPeerManager22initAWDLStateTrackInfoEvE22kalloc_type_view_25066
+ __ZZN22IO80211AWDLPeerManager28freeAwdlPacketDescriptorPoolEvE22kalloc_type_view_40827
+ __ZZN22IO80211AWDLPeerManager28initAwdlPacketDescriptorPoolEjE22kalloc_type_view_40811
+ __ZZN22IO80211AWDLPeerManager33realTimeStatsGetSkywalkStatisticsEvE22kalloc_type_view_30699
+ __ZZN22IO80211AWDLPeerManager33realTimeStatsGetSkywalkStatisticsEvE22kalloc_type_view_30729
+ __ZZN22IO80211AWDLPeerManager4freeEvE21kalloc_type_view_2717
+ __ZZN22IO80211AWDLPeerManager4freeEvE21kalloc_type_view_2728
+ __ZZN23IO80211PeerCacheManager4freeEvE19kalloc_type_view_58
+ __ZZN23IO80211PeerCacheManager6createEvE19kalloc_type_view_36
+ __ZZN24IO80211RangingManagerExt13rangingResultEP25apple80211_ranging_peer_tE21kalloc_type_view_2528
+ __ZZN24IO80211RangingManagerExt13rangingResultEP25apple80211_ranging_peer_tE21kalloc_type_view_2534
+ __ZZN24IO80211RangingManagerExt16getRangingResultEP35apple80211_ranging_peer_list_data_tbE21kalloc_type_view_2340
+ __ZZN24IO80211RangingManagerExt16getRangingResultEP35apple80211_ranging_peer_list_data_tbE21kalloc_type_view_2342
+ __ZZN24IO80211RangingManagerExt17_rangingCompletedEP10ether_addrP35io80211_ranging_manager_result_nodeE21kalloc_type_view_2448
+ __ZZN24IO80211RangingManagerExt17_rangingCompletedEP10ether_addrP35io80211_ranging_manager_result_nodeE21kalloc_type_view_2450
+ __ZZN24IO80211RangingManagerExt19freePeerNodeTimeoutEP8OSObjectP18IO80211TimerSourceE21kalloc_type_view_2058
+ __ZZN24IO80211RangingManagerExt19freePeerNodeTimeoutEP8OSObjectP18IO80211TimerSourceE21kalloc_type_view_2070
+ __ZZN24IO80211RangingManagerExt19freePeerNodeTimeoutEP8OSObjectP18IO80211TimerSourceE21kalloc_type_view_2075
+ __ZZN25IO80211NANDataPathManager17deleteNanInfoListEPP13ndp_info_nodeE21kalloc_type_view_5129
+ __ZZN25IO80211NANDataPathManager19addEntryNanInfoListEPP13ndp_info_nodePhtjjE21kalloc_type_view_5078
- __Z22_macAddressEqualAndLruP8OSObjectP22IO80211QueueDescriptorPvP13mapExtraParam
- __ZL13_doMonitoringP8OSObjectP22IO80211QueueDescriptorPvP13mapExtraParam
- __ZZN18IO80211PeerManager17initWithInterfaceEP23IO80211VirtualInterfaceP23IO80211SkywalkInterfaceE21kalloc_type_view_1166
- __ZZN18IO80211PeerManager4freeEvE21kalloc_type_view_1875
- __ZZN21IO80211RangingManager13rangingResultEP25apple80211_ranging_peer_tE21kalloc_type_view_1611
- __ZZN21IO80211RangingManager19freePeerNodeTimeoutEP8OSObjectP18IO80211TimerSourceE21kalloc_type_view_1394
- __ZZN21IO80211RangingManager19freePeerNodeTimeoutEP8OSObjectP18IO80211TimerSourceE21kalloc_type_view_1401
- __ZZN21IO80211RangingManager19freePeerNodeTimeoutEP8OSObjectP18IO80211TimerSourceE21kalloc_type_view_1404
- __ZZN22IO80211AWDLPeerManager10growAFRingEvE22kalloc_type_view_19457
- __ZZN22IO80211AWDLPeerManager10growAFRingEvE22kalloc_type_view_19469
- __ZZN22IO80211AWDLPeerManager12shrinkAFRingEvE22kalloc_type_view_19493
- __ZZN22IO80211AWDLPeerManager12shrinkAFRingEvE22kalloc_type_view_19505
- __ZZN22IO80211AWDLPeerManager13freeResourcesEvE21kalloc_type_view_2665
- __ZZN22IO80211AWDLPeerManager17initWithInterfaceEP23IO80211VirtualInterfaceP10ether_addrE21kalloc_type_view_2132
- __ZZN22IO80211AWDLPeerManager17initWithInterfaceEP23IO80211VirtualInterfaceP10ether_addrE21kalloc_type_view_2619
- __ZZN22IO80211AWDLPeerManager22initAWDLStateTrackInfoEvE22kalloc_type_view_25007
- __ZZN22IO80211AWDLPeerManager28freeAwdlPacketDescriptorPoolEvE22kalloc_type_view_40760
- __ZZN22IO80211AWDLPeerManager28initAwdlPacketDescriptorPoolEjE22kalloc_type_view_40744
- __ZZN22IO80211AWDLPeerManager33realTimeStatsGetSkywalkStatisticsEvE22kalloc_type_view_30638
- __ZZN22IO80211AWDLPeerManager33realTimeStatsGetSkywalkStatisticsEvE22kalloc_type_view_30668
- __ZZN22IO80211AWDLPeerManager4freeEvE21kalloc_type_view_2712
- __ZZN22IO80211AWDLPeerManager4freeEvE21kalloc_type_view_2723
- __ZZN23IO80211PeerCacheManager4freeEvE19kalloc_type_view_48
- __ZZN23IO80211PeerCacheManager6createEvE19kalloc_type_view_35
- __ZZN24IO80211RangingManagerExt13rangingResultEP25apple80211_ranging_peer_tE21kalloc_type_view_2516
- __ZZN24IO80211RangingManagerExt13rangingResultEP25apple80211_ranging_peer_tE21kalloc_type_view_2522
- __ZZN24IO80211RangingManagerExt16getRangingResultEP35apple80211_ranging_peer_list_data_tbE21kalloc_type_view_2330
- __ZZN24IO80211RangingManagerExt16getRangingResultEP35apple80211_ranging_peer_list_data_tbE21kalloc_type_view_2332
- __ZZN24IO80211RangingManagerExt17_rangingCompletedEP10ether_addrP35io80211_ranging_manager_result_nodeE21kalloc_type_view_2436
- __ZZN24IO80211RangingManagerExt17_rangingCompletedEP10ether_addrP35io80211_ranging_manager_result_nodeE21kalloc_type_view_2438
- __ZZN24IO80211RangingManagerExt19freePeerNodeTimeoutEP8OSObjectP18IO80211TimerSourceE21kalloc_type_view_2051
- __ZZN24IO80211RangingManagerExt19freePeerNodeTimeoutEP8OSObjectP18IO80211TimerSourceE21kalloc_type_view_2061
- __ZZN24IO80211RangingManagerExt19freePeerNodeTimeoutEP8OSObjectP18IO80211TimerSourceE21kalloc_type_view_2063
- __ZZN25IO80211NANDataPathManager17deleteNanInfoListEPP13ndp_info_nodeE21kalloc_type_view_5122
- __ZZN25IO80211NANDataPathManager19addEntryNanInfoListEPP13ndp_info_nodePhtjjE21kalloc_type_view_5071
- ___FUNCTION__._ZN25IO80211P2PDataPathManager37removeAllAWDLPeerFromFWCachedPeerListEv
CStrings:
+ "\"IO80211_kexts-1592.2\""
+ "%s: ALERT: DPKA No keep alives from %02X:%02X:%02X:%02X:%02X:%02X for %u msecs, but %s active since %u msecs, state change since %u ms\n"
+ "%s: ALERT: DPKA Tearing down session from %02X:%02X:%02X:%02X:%02X:%02X - KA timeout %u ms (threshold %u), dataLinkCount %u, timeSinceTxRx %u ms (threshold %u), state change since %u ms, %s active since %u ms\n"
+ "%s: ERROR: Peer %02X:%02X:%02X:%02X:%02X:%02X could not be added, dropping beacon\n"
+ "%s: ERROR: Peer:%02X:%02X:%02X:%02X:%02X:%02X could not be added, dropping PASN action frame\n"
+ "%s:%u %02X:%02X:%02X:%02X:%02X:%02X (same object) already cached during the gate yield, skipping insert\n"
+ "%s:%u WARNING: different peer object for %02X:%02X:%02X:%02X:%02X:%02X cached during the gate yield, requested peer not inserted\n"
+ "%s[%d] : RoamChanSeq reason=%d shouldClear=%d roamChanSeqInEffect=%d joiningInProgress=%d deviceCannotRoamDuringAWDL=%d -> %s\n"
+ "%s[%d]: Null peer in chain, aborting walk\n"
+ "%s[%d]: Time since host join start %u ms, no roam channel sequence in effect, clearing join in progress\n"
+ "%s[%d]:: ERROR: Failed to allocate peersToDelete array (snapCap=%u); skipping FW cache cleanup\n"
+ "22121"
+ "Dec  4 2026 23:11:07"
+ "IO80211PeerManager:%s:%06u, lockDataPath failed, skipping monitor pass\n"
+ "IO80211PeerManager:%s:%06u, monitor snapshot alloc failed\n"
+ "IO80211_kexts-1592.2"
+ "OSSharedPtr<IO80211Peer> IO80211RangingManager::_findIO80211Peer(struct ether_addr *, bool)"
+ "OSSharedPtr<IO80211Peer> IO80211RangingManagerExt::_findIO80211Peer(struct ether_addr *, bool)"
+ "clearRoamChannelSequence"
+ "clearing"
+ "deferred"
+ "tx/rx"
- "\"IO80211_kexts-1590.5\""
- "%s: ALERT: DPKA No keep alives from %02X:%02X:%02X:%02X:%02X:%02X for %u msecs, but tx/rx active since %u msecs, state change since %u ms\n"
- "%s: ALERT: DPKA Tearing down session from %02X:%02X:%02X:%02X:%02X:%02X - KA timeout %u ms (threshold %u), dataLinkCount %u, timeSinceTxRx %u ms (threshold %u), state change since %u ms\n"
- "%s[%d] : DeviceCannotRoamDuringAWDL %d RoamChanSeqInEffect %d\n"
- "%s[%d] : DeviceCannotRoamDuringAWDL %d RoamChanSeqInEffect %d RoamStatus %d\n"
- "2212"
- "IO80211Peer *IO80211RangingManager::_findIO80211Peer(struct ether_addr *, bool)"
- "IO80211Peer *IO80211RangingManagerExt::_findIO80211Peer(struct ether_addr *, bool)"
- "IO80211_kexts-1590.5"
- "Nov 14 2026 16:36:31"
```
