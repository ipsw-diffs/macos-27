## IOAnalytics

> `/System/Library/HIDPlugins/SessionFilters/IOAnalytics.plugin/Contents/MacOS/IOAnalytics`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA.__data`

```diff

-1219.60.11.0.0
-  __TEXT.__text: 0x16004
-  __TEXT.__auth_stubs: 0x4c0
-  __TEXT.__objc_stubs: 0xfe0
-  __TEXT.__objc_methlist: 0xef4
-  __TEXT.__const: 0x80
-  __TEXT.__objc_methname: 0x13ac
-  __TEXT.__cstring: 0x1c86
-  __TEXT.__oslogstring: 0x159b
-  __TEXT.__objc_classname: 0x132
-  __TEXT.__objc_methtype: 0x50d
-  __TEXT.__gcc_except_tab: 0x11c
+1219.80.7.0.0
+  __TEXT.__text: 0x18310
+  __TEXT.__auth_stubs: 0x4f0
+  __TEXT.__objc_stubs: 0x1260
+  __TEXT.__objc_methlist: 0x1094
+  __TEXT.__const: 0xa0
+  __TEXT.__objc_methname: 0x167b
+  __TEXT.__cstring: 0x1d6e
+  __TEXT.__oslogstring: 0x189f
+  __TEXT.__objc_classname: 0x153
+  __TEXT.__objc_methtype: 0x543
+  __TEXT.__gcc_except_tab: 0x1b4
   __TEXT.__ustring: 0xa
-  __TEXT.__unwind_info: 0x5f8
-  __DATA_CONST.__const: 0xb18
-  __DATA_CONST.__cfstring: 0x2c60
-  __DATA_CONST.__objc_classlist: 0x70
+  __TEXT.__unwind_info: 0x688
+  __DATA_CONST.__const: 0xb48
+  __DATA_CONST.__cfstring: 0x2e00
+  __DATA_CONST.__objc_classlist: 0x78
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x18
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_superrefs: 0x68
+  __DATA_CONST.__objc_superrefs: 0x70
   __DATA_CONST.__objc_intobj: 0x480
-  __DATA_CONST.__objc_arraydata: 0xa0
+  __DATA_CONST.__objc_arraydata: 0x170
   __DATA_CONST.__objc_arrayobj: 0x60
-  __DATA_CONST.__objc_dictobj: 0x78
-  __DATA_CONST.__auth_got: 0x270
-  __DATA_CONST.__got: 0xd0
-  __DATA.__objc_const: 0x1b00
-  __DATA.__objc_selrefs: 0x5c0
-  __DATA.__objc_ivar: 0x168
-  __DATA.__objc_data: 0x460
+  __DATA_CONST.__objc_dictobj: 0x168
+  __DATA_CONST.__auth_got: 0x288
+  __DATA_CONST.__got: 0xf0
+  __DATA.__objc_const: 0x1d80
+  __DATA.__objc_selrefs: 0x670
+  __DATA.__objc_ivar: 0x190
+  __DATA.__objc_data: 0x4b0
   __DATA.__data: 0x178
   __DATA.__bss: 0xd0
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 561
-  Symbols:   1203
-  CStrings:  860
+  Functions: 614
+  Symbols:   1297
+  CStrings:  916
 
Symbols:
+ -[IOAnalyticsHIDSessionFilter setTransportSnapshotAnalytics:]
+ -[IOAnalyticsHIDSessionFilter transportSnapshotAnalytics]
+ -[IOPortTransportSnapshotAnalytics .cxx_destruct]
+ -[IOPortTransportSnapshotAnalytics _copyActiveTransportMatchingDict]
+ -[IOPortTransportSnapshotAnalytics _copyDailyTopologyUUIDForPortType:portNumber:topologyUUID:]
+ -[IOPortTransportSnapshotAnalytics _copyTransportInfo:]
+ -[IOPortTransportSnapshotAnalytics _handleSettleTimer]
+ -[IOPortTransportSnapshotAnalytics _handleTransportMatch:]
+ -[IOPortTransportSnapshotAnalytics _scheduleDailySnapshot]
+ -[IOPortTransportSnapshotAnalytics _scheduleTransportSnapshot]
+ -[IOPortTransportSnapshotAnalytics _sendTransportSnapshot]
+ -[IOPortTransportSnapshotAnalytics _startEventMonitoring]
+ -[IOPortTransportSnapshotAnalytics _stopEventMonitoring]
+ -[IOPortTransportSnapshotAnalytics analyticsEventsEnabled]
+ -[IOPortTransportSnapshotAnalytics dailyTimer]
+ -[IOPortTransportSnapshotAnalytics init]
+ -[IOPortTransportSnapshotAnalytics ioNotificationPort]
+ -[IOPortTransportSnapshotAnalytics ioServiceMatchingIterator]
+ -[IOPortTransportSnapshotAnalytics log]
+ -[IOPortTransportSnapshotAnalytics monitoring]
+ -[IOPortTransportSnapshotAnalytics queue]
+ -[IOPortTransportSnapshotAnalytics setAnalyticsEventsEnabled:]
+ -[IOPortTransportSnapshotAnalytics setDailyTimer:]
+ -[IOPortTransportSnapshotAnalytics setIoNotificationPort:]
+ -[IOPortTransportSnapshotAnalytics setIoServiceMatchingIterator:]
+ -[IOPortTransportSnapshotAnalytics setLog:]
+ -[IOPortTransportSnapshotAnalytics setMonitoring:]
+ -[IOPortTransportSnapshotAnalytics setQueue:]
+ -[IOPortTransportSnapshotAnalytics setSettleTimer:]
+ -[IOPortTransportSnapshotAnalytics setStarted:]
+ -[IOPortTransportSnapshotAnalytics settleTimer]
+ -[IOPortTransportSnapshotAnalytics start]
+ -[IOPortTransportSnapshotAnalytics started]
+ -[IOPortTransportSnapshotAnalytics stop]
+ /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAnalytics.build/Objects-normal/arm64e/IOAnalyticsConstants_IOPort_Transport_Snapshot.o
+ /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Binaries/CoreAccessories/install/TempContent/Objects/CoreAccessories.build/IOAnalytics.build/Objects-normal/arm64e/IOPortTransportSnapshotAnalytics.o
+ GCC_except_table7
+ IOAnalyticsConstants_IOPort_Transport_Snapshot.m
+ IOPortTransportSnapshotAnalytics.m
+ _CC_SHA256
+ _DailyNSUUIDFromString
+ _OBJC_CLASS_$_IOPortTransportSnapshotAnalytics
+ _OBJC_CLASS_$_NSCalendar
+ _OBJC_CLASS_$_NSCountedSet
+ _OBJC_CLASS_$_NSDate
+ _OBJC_IVAR_$_IOAnalyticsHIDSessionFilter._transportSnapshotAnalytics
+ _OBJC_IVAR_$_IOPortTransportSnapshotAnalytics._analyticsEventsEnabled
+ _OBJC_IVAR_$_IOPortTransportSnapshotAnalytics._dailyTimer
+ _OBJC_IVAR_$_IOPortTransportSnapshotAnalytics._ioNotificationPort
+ _OBJC_IVAR_$_IOPortTransportSnapshotAnalytics._ioServiceMatchingIterator
+ _OBJC_IVAR_$_IOPortTransportSnapshotAnalytics._log
+ _OBJC_IVAR_$_IOPortTransportSnapshotAnalytics._monitoring
+ _OBJC_IVAR_$_IOPortTransportSnapshotAnalytics._queue
+ _OBJC_IVAR_$_IOPortTransportSnapshotAnalytics._settleTimer
+ _OBJC_IVAR_$_IOPortTransportSnapshotAnalytics._started
+ _OBJC_METACLASS_$_IOPortTransportSnapshotAnalytics
+ __OBJC_$_INSTANCE_METHODS_IOPortTransportSnapshotAnalytics
+ __OBJC_$_INSTANCE_VARIABLES_IOPortTransportSnapshotAnalytics
+ __OBJC_$_PROP_LIST_IOPortTransportSnapshotAnalytics
+ __OBJC_CLASS_RO_$_IOPortTransportSnapshotAnalytics
+ __OBJC_METACLASS_RO_$_IOPortTransportSnapshotAnalytics
+ ___40-[IOPortTransportSnapshotAnalytics stop]_block_invoke
+ ___41-[IOPortTransportSnapshotAnalytics start]_block_invoke
+ ___57-[IOPortTransportSnapshotAnalytics _startEventMonitoring]_block_invoke
+ ___58-[IOPortTransportSnapshotAnalytics _sendTransportSnapshot]_block_invoke
+ __transportsMatched
+ _dispatch_walltime
+ _kACCCoreAnalytics_IOPort_Field_TopologyUUID
+ _kACCCoreAnalytics_IOPort_Transport_Field_TransportIndex
+ _kACCCoreAnalytics_IOPort_Transport_Field_TransportType
+ _kACCCoreAnalytics_IOPort_Transport_Snapshot_Event
+ _kACCCoreAnalytics_IOPort_Transport_Snapshot_Field_NumBuiltInPortsOfTypeActive
+ _kACCCoreAnalytics_IOPort_Transport_Snapshot_Field_NumBuiltInTransportsOfTypeActive
+ _objc_msgSend$_copyActiveTransportMatchingDict
+ _objc_msgSend$_copyDailyTopologyUUIDForPortType:portNumber:topologyUUID:
+ _objc_msgSend$_copyTransportInfo:
+ _objc_msgSend$_handleSettleTimer
+ _objc_msgSend$_handleTransportMatch:
+ _objc_msgSend$_scheduleDailySnapshot
+ _objc_msgSend$_scheduleTransportSnapshot
+ _objc_msgSend$_sendTransportSnapshot
+ _objc_msgSend$countForObject:
+ _objc_msgSend$currentCalendar
+ _objc_msgSend$dailyTimer
+ _objc_msgSend$dataUsingEncoding:
+ _objc_msgSend$date
+ _objc_msgSend$initWithUUIDBytes:
+ _objc_msgSend$isEqualToString:
+ _objc_msgSend$nextDateAfterDate:matchingHour:minute:second:options:
+ _objc_msgSend$setDailyTimer:
+ _objc_msgSend$setSettleTimer:
+ _objc_msgSend$settleTimer
+ _objc_msgSend$timeIntervalSince1970
+ _objc_retainAutoreleasedReturnValue
CStrings:
+ "\v"
+ "%@|%ld"
+ "@\"IOPortTransportSnapshotAnalytics\""
+ "@40@0:8@16@24^@32"
+ "Active"
+ "ConnectionActive"
+ "Could not find topology UUID! (portType: %@)"
+ "Could not find topology UUID! (portType: %@, portNumber: %@)"
+ "Could not find transport info! (portType: %@, portNumber: %@, transportType: %@)"
+ "Failed to create settle timer"
+ "IONotificationPortCreate failed"
+ "IOParentMatch"
+ "IOPortTransportSnapshotAnalytics"
+ "IOPortTransportState"
+ "IOServiceGetMatchingServices failed for ports: %08x"
+ "IOServiceGetMatchingServices failed for transports: %08x"
+ "No active transports - nothing to send"
+ "NumBuiltInPortsOfTypeActive"
+ "NumBuiltInTransportsOfTypeActive"
+ "ParentPortBuiltIn"
+ "Scheduling daily snapshot... (nextDate: %{public}@)"
+ "Sending %lu analytics event(s)... (eventName: %@, topologyUUID: %{public}@, dailyTopologyUUID: %{public}@)"
+ "Sending transport snapshot..."
+ "Settle timer fired! (settleTimeS: %d)"
+ "T@\"IOPortTransportSnapshotAnalytics\",&,N,V_transportSnapshotAnalytics"
+ "T@\"NSObject<OS_dispatch_source>\",&,N,V_dailyTimer"
+ "T@\"NSObject<OS_dispatch_source>\",&,N,V_settleTimer"
+ "Topology or UTC date changed while taking snapshot - rescheduling..."
+ "TopologyUUID"
+ "Transport matched! (transportDescription: %{public}@, registryEntryID: 0x%llx)"
+ "TransportDescription"
+ "TransportType"
+ "_copyActiveTransportMatchingDict"
+ "_copyDailyTopologyUUIDForPortType:portNumber:topologyUUID:"
+ "_copyTransportInfo:"
+ "_handleSettleTimer"
+ "_handleTransportMatch:"
+ "_scheduleDailySnapshot"
+ "_scheduleTransportSnapshot"
+ "_sendTransportSnapshot"
+ "_settleTimer"
+ "_transportSnapshotAnalytics"
+ "com.apple.ioport.transport.snapshot"
+ "countForObject:"
+ "currentCalendar"
+ "dailyTimer"
+ "dataUsingEncoding:"
+ "date"
+ "initWithUUIDBytes:"
+ "isEqualToString:"
+ "nextDateAfterDate:matchingHour:minute:second:options:"
+ "setDailyTimer:"
+ "setSettleTimer:"
+ "setTransportSnapshotAnalytics:"
+ "settleTimer"
+ "timeIntervalSince1970"
+ "transportSnapshotAnalytics"
- "\n"
```
