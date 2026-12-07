## DoNotDisturbServer

> `/System/Library/PrivateFrameworks/DoNotDisturbServer.framework/Versions/A/DoNotDisturbServer`

```diff

 511.3.10.0.0
-  __TEXT.__text: 0xc47a0
-  __TEXT.__objc_methlist: 0xa88c
+  __TEXT.__text: 0xc4d08
+  __TEXT.__objc_methlist: 0xa89c
   __TEXT.__const: 0x6b8
-  __TEXT.__cstring: 0x88c5
-  __TEXT.__oslogstring: 0x1055f
-  __TEXT.__gcc_except_tab: 0xf00
+  __TEXT.__cstring: 0x8945
+  __TEXT.__oslogstring: 0x1063f
+  __TEXT.__gcc_except_tab: 0xf14
   __TEXT.__swift5_typeref: 0x29c
   __TEXT.__swift5_capture: 0x160
   __TEXT.__swift5_fieldmd: 0x144

   __TEXT.__swift_as_entry: 0x2c
   __TEXT.__swift_as_ret: 0x2c
   __TEXT.__swift_as_cont: 0x2c
-  __TEXT.__unwind_info: 0x3720
+  __TEXT.__unwind_info: 0x3728
   __TEXT.__eh_frame: 0x578
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __DATA_CONST.__objc_catlist: 0x140
   __DATA_CONST.__objc_protolist: 0x3e0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4ba0
+  __DATA_CONST.__objc_selrefs: 0x4bc8
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x3e8
   __DATA_CONST.__objc_arraydata: 0x358
   __DATA_CONST.__got: 0xe30
   __AUTH_CONST.__const: 0x3028
-  __AUTH_CONST.__cfstring: 0x71e0
+  __AUTH_CONST.__cfstring: 0x7280
   __AUTH_CONST.__objc_const: 0x259f0
   __AUTH_CONST.__objc_arrayobj: 0x108
   __AUTH_CONST.__objc_intobj: 0x2d0

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 3899
-  Symbols:   9151
-  CStrings:  2135
+  Functions: 3901
+  Symbols:   9158
+  CStrings:  2139
 
Symbols:
+ -[IDSDevice(DNDServer) _dnds_logWithType:message:]
+ _DNDSLoggableDeviceIdentifier
+ _objc_msgSend$_dnds_logWithType:message:
+ _objc_msgSend$canSend
+ _objc_msgSend$isCloudConnected
+ _objc_msgSend$modelIdentifier
+ _objc_msgSend$serviceName
Functions:
+ _DNDSLoggableDeviceIdentifier
+ -[IDSDevice(DNDServer) _dnds_logWithType:message:]
~ -[DNDSPairedDeviceStateMonitor _queue_updateCloudDevices] : 1404 -> 1368
~ -[DNDSPairedDeviceStateMonitor service:nearbyDevicesChanged:] : 196 -> 444
~ -[DNDSPairedDeviceStateMonitor service:devicesChanged:] : 224 -> 472
~ -[DNDSModernAssertionSyncManager syncService:didReceiveMessage:withVersionNumber:messageType:fromDeviceIdentifier:] : 372 -> 428
~ -[DNDSIDSSyncService service:account:incomingMessage:fromID:context:] : 948 -> 1088
~ _DNDSRedactSysdiagnose : 80 -> 96
~ ___55-[DNDSRemoteServiceProvider handleMeDeviceStateUpdate:]_block_invoke : 344 -> 348
~ -[DNDSModernAssertionSyncManager syncService:shouldAcceptIncomingMessage:withVersionNumber:messageType:fromDeviceIdentifier:].cold.2 : 84 -> 148
~ -[DNDSModernAssertionSyncManager _queue_handleMessage:withVersionNumber:fromDeviceIdentifier:].cold.3 : 60 -> 120
~ ___112-[DNDSIDSSyncEngine syncService:shouldAcceptIncomingMessage:withVersionNumber:messageType:fromDeviceIdentifier:]_block_invoke.cold.2 : 100 -> 164
CStrings:
+ "%{public}@: deviceIdentifier=%{public}@, model=%{public}@, build=%{public}@, isLocallyPaired=%{BOOL}d, isActive=%{BOOL}d, isConnected=%{BOOL}d, isNearby=%{BOOL}d, isCloudConnected=%{BOOL}d, device=%{private}@"
+ "<unresolved IDS sender>"
+ "Cloud devices changed; monitor=%{public}@, previousDevices=%{private}@, devices=%{private}@"
+ "Current DND sync status: cloud devices=%{private}@, settings=%{public}@"
+ "Delivering 'Me Device' state update: pid=%d, meDeviceStatus=%{public}@, meDeviceName=%{private}@, connection=%{public}@"
+ "Device class was invalid, deviceType=%ld"
+ "Device protocol version was invalid"
+ "Devices changed"
+ "Devices changed, count=%lu"
+ "Did receive updated 'Me Device' state, will handle; meDeviceStatus=%{public}@, meDeviceName=%{private}@"
+ "Nearby devices changed"
+ "Nearby devices changed, count=%lu"
+ "Paired devices updated; monitor=%{public}@, previousDevice=%{private}@, device=%{private}@"
+ "Received message from sync service; syncService=%p, message=%{private}@, versionNumber=%lu, deviceIdentifier=%{public}@"
+ "Received sync data: service=%{public}@, account=%{private}@, accountServiceName=%{public}@, accountIsActive=%{BOOL}d, accountCanSend=%{BOOL}d, identifier=%{public}@, message=%{private}@, fromID=%{private}@, deviceIdentifier=%{public}@, context=%{private}@"
+ "Rejecting incoming message as it is not from the active device: deviceIdentifier=%{public}@, pairedDevice=%{private}@"
+ "Send sync data: identifier=%{public}@; Destinations: %{private}@"
+ "findmylocate: current 'Me Device' state determined; meDeviceStatus=%{public}@, meDeviceName=%{private}@"
+ "findmylocate: current 'Me Device' state loaded from store; meDeviceStatus=%{public}@, meDeviceName=%{private}@"
+ "notifying listeners of a change to 'Me Device' state; meDeviceStatus=%{public}@, meDeviceName=%{private}@"
- "Cloud devices changed; monitor=%{public}@, previousDevices=%{public}@, devices=%{public}@"
- "Current DND sync status: cloud devices=%{public}@, settings=%{public}@"
- "Delivering 'Me Device' state update: pid=%d, meDeviceStatus=%{public}@, meDeviceName=%{public}@, connection=%{public}@"
- "Device class was invalid: device=%{public}@"
- "Device protocol version was invalid: device=%{public}@"
- "Devices changed, devices=%{public}@"
- "Did receive updated 'Me Device' state, will handle; meDeviceStatus=%{public}@, meDeviceName=%{public}@"
- "Nearby devices changed, devices=%{public}@"
- "Paired devices updated; monitor=%{public}@, previousDevice=%{public}@, device=%{public}@"
- "Received message from sync service; syncService=%p, message=%{public}@, versionNumber=%lu, deviceIdentifier=%{public}@"
- "Received sync data: service=%{public}@, account=%{public}@, identifier=%{public}@, message=%{public}@, deviceIdentifier=%@, context=%{public}@"
- "Rejecting incoming message as it is not from the active device: deviceIdentifier=%{public}@, pairedDevice=%{public}@"
- "Send sync data: identifier=%{public}@; Destinations: %@"
- "findmylocate: current 'Me Device' state determined; meDeviceStatus=%{public}@, meDeviceName=%{public}@"
- "findmylocate: current 'Me Device' state loaded from store; meDeviceStatus=%{public}@, meDeviceName=%{public}@"
- "notifying listeners of a change to 'Me Device' state; meDeviceStatus=%{public}@, meDeviceName=%{public}@"
```
