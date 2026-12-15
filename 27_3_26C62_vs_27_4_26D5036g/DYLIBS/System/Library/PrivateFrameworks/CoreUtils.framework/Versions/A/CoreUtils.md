## CoreUtils

> `/System/Library/PrivateFrameworks/CoreUtils.framework/Versions/A/CoreUtils`

```diff

-920.6.0.0.0
-  __TEXT.__text: 0x11df60
+930.2.0.0.0
+  __TEXT.__text: 0x11e270
   __TEXT.__objc_methlist: 0xa450
-  __TEXT.__cstring: 0x1e79c
-  __TEXT.__const: 0x22dc
-  __TEXT.__gcc_except_tab: 0x1af4
-  __TEXT.__oslogstring: 0x4978
-  __TEXT.__unwind_info: 0x49c0
+  __TEXT.__cstring: 0x1e81f
+  __TEXT.__const: 0x22ec
+  __TEXT.__gcc_except_tab: 0x1b08
+  __TEXT.__oslogstring: 0x49c8
+  __TEXT.__unwind_info: 0x49c8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 5873
-  Symbols:   11579
-  CStrings:  4911
+  Functions: 5874
+  Symbols:   11603
+  CStrings:  4917
 
Symbols:
+ GCC_except_table5453
+ GCC_except_table5464
+ GCC_except_table5714
+ GCC_except_table5727
+ __PairingSessionFindPeerKeychain
+ _objc_msgSend$invalidationHandler
+ _objc_msgSend$setCallChangedHandler:
+ _objc_msgSend$setClamshellModeChangedHandler:
+ _objc_msgSend$setConsoleUserChangedHandler:
+ _objc_msgSend$setFamilyUpdatedHandler:
+ _objc_msgSend$setFirstUnlockHandler:
+ _objc_msgSend$setForegroundAppChangedHandler:
+ _objc_msgSend$setLocationVisitsChangedHandler:
+ _objc_msgSend$setManateeChangedHandler:
+ _objc_msgSend$setMeDeviceChangedHandler:
+ _objc_msgSend$setMotionHandler:
+ _objc_msgSend$setNetFlagsChangedHandler:
+ _objc_msgSend$setNetInterfacesChangedHandler:
+ _objc_msgSend$setPowerUnlimitedChangedHandler:
+ _objc_msgSend$setPrimaryAppleIDChangedHandler:
+ _objc_msgSend$setRegionChangedHandler:
+ _objc_msgSend$setRotatingIdentifierChangedHandler:
+ _objc_msgSend$setScreenLockedChangedHandler:
+ _objc_msgSend$setScreenSaverChangedHandler:
+ _objc_msgSend$setScreenStateChangedHandler:
+ _objc_msgSend$setSystemLockStateChangedHandler:
+ _objc_msgSend$setSystemNameChangedHandler:
+ _objc_msgSend$setSystemUIChangedHandler:
- GCC_except_table5452
- GCC_except_table5463
- GCC_except_table5712
- GCC_except_table5726
Functions:
~ -[CUPairingDaemon _savePairedPeer:options:removeAdminAllowed:] : 3204 -> 3600
~ ___47-[CUSystemMonitorImp _invokeBlock:passingTest:]_block_invoke : 32 -> 40
~ ___51-[CUSystemMonitorImp _bluetoothAddressMonitorStart]_block_invoke.93 : 84 -> 88
~ ___38-[CUSystemMonitorImp _callInfoChanged]_block_invoke : 84 -> 88
~ ___59-[CUSystemMonitorImp _clamshellChangedWithService:initial:]_block_invoke : 84 -> 88
~ ___40-[CUSystemMonitorImp _familyGetMembers:]_block_invoke.132 : 84 -> 88
~ ___44-[CUSystemMonitorImp _foregroundAppChanged:]_block_invoke : 84 -> 88
~ ___51-[CUSystemMonitorImp _locationVisitUpdate:arrived:]_block_invoke : 84 -> 88
~ ___34-[CUSystemMonitorImp _manateeRead]_block_invoke.169 : 84 -> 88
~ ___64-[CUSystemMonitorImp _meDeviceCheckCompletion:error:firstCheck:]_block_invoke : 84 -> 88
~ ___38-[CUSystemMonitorImp _meDeviceUpdate:]_block_invoke : 84 -> 88
~ ___51-[CUSystemMonitorImp _motionMonitorHandleActivity:]_block_invoke : 84 -> 88
~ ___58-[CUSystemMonitorImp _netInterfaceMonitorHandleActivated:]_block_invoke : 84 -> 88
~ ___58-[CUSystemMonitorImp _netInterfaceMonitorHandleActivated:]_block_invoke_3 : 84 -> 88
~ ___58-[CUSystemMonitorImp _netInterfaceMonitorHandleActivated:]_block_invoke_5 : 84 -> 88
~ ___61-[CUSystemMonitorImp _netInterfaceMonitorHandleFlagsChanged:]_block_invoke : 84 -> 88
~ ___65-[CUSystemMonitorImp _netInterfaceMonitorHandlePrimaryIPChanged:]_block_invoke : 84 -> 88
~ ___70-[CUSystemMonitorImp _netInterfaceMonitorHandlePrimaryNetworkChanged:]_block_invoke : 84 -> 88
~ ___49-[CUSystemMonitorImp _powerUnlimitedMonitorStart]_block_invoke.231 : 84 -> 88
~ ___46-[CUSystemMonitorImp _primaryAppleIDChanged2:]_block_invoke : 84 -> 88
~ ___62-[CUSystemMonitorImp _regionMonitorUpdateLocationsOfInterest:]_block_invoke : 84 -> 88
~ ___46-[CUSystemMonitorImp _regionMonitorUpdateMCC:]_block_invoke : 84 -> 88
~ ___51-[CUSystemMonitorImp _rotatingIdentifierTimerFired]_block_invoke : 84 -> 88
~ ___42-[CUSystemMonitorImp _screenLockedChanged]_block_invoke : 84 -> 88
~ ___37-[CUSystemMonitorImp _screenChanged:]_block_invoke : 84 -> 88
~ ___42-[CUSystemMonitorImp _screenSaverChanged:]_block_invoke : 84 -> 88
~ ___54-[CUSystemMonitorImp _systemConfigConsoleUserChanged:]_block_invoke : 84 -> 88
~ ___63-[CUSystemMonitorImp _systemConfigNetInterfaceChanged:initial:]_block_invoke : 84 -> 88
~ ___53-[CUSystemMonitorImp _systemConfigSystemNameChanged:]_block_invoke : 84 -> 88
~ ___45-[CUSystemMonitorImp _systemLockStateUpdate:]_block_invoke : 84 -> 88
~ ___51-[CUSystemMonitorImp _systemUIMonitorChangedFlags:]_block_invoke : 84 -> 88
~ ___47-[CUSystemMonitorImp _firstUnlockMonitorCheck:]_block_invoke.402 : 84 -> 88
~ ___47-[CUSystemMonitorImp _wifiMonitorStateChanged:]_block_invoke : 84 -> 88
~ ___42-[CUSystemMonitor activateWithCompletion:]_block_invoke.783 : 164 -> 168
~ -[CUSystemMonitor invalidate] : 124 -> 128
~ ___29-[CUSystemMonitor invalidate]_block_invoke : 668 -> 576
~ _LogHTTP : 812 -> 924
~ _PairingSessionFindPeerEx : 2220 -> 1688
~ _PairingSessionSavePeer : 1424 -> 1556
+ __PairingSessionFindPeerKeychain
CStrings:
+ "### Reject key change for existing peer: %.*s"
+ "### Reject key change for existing peer: %@"
+ "%.1H\n"
+ "%s%{text}%s"
+ "%{text}%s"
+ "<< BINARY DATA >>\n"
+ "OSStatus PairingSessionSavePeer(PairingSessionRef, const void *, size_t, const uint8_t *)"
+ "Replacing key for existing peer: %@"
- "%s%{text}%{text}%s"
- "%s%{text}<< BINARY DATA >>\n%.1H\n"
```
