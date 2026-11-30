## MediaExperience

> `/System/Library/PrivateFrameworks/MediaExperience.framework/Versions/A/MediaExperience`

```diff

-390.9.1.0.0
-  __TEXT.__text: 0x965d4
+390.9.1.5.1
+  __TEXT.__text: 0x97e9c
   __TEXT.__delay_helper: 0xdc
   __TEXT.__lazy_helpers: 0xa8
   __TEXT.__objc_methlist: 0x1e54
   __TEXT.__const: 0x1f8
-  __TEXT.__cstring: 0x12249
-  __TEXT.__oslogstring: 0x10564
-  __TEXT.__gcc_except_tab: 0x10c4
+  __TEXT.__cstring: 0x12552
+  __TEXT.__oslogstring: 0x10bde
+  __TEXT.__gcc_except_tab: 0x10b4
   __TEXT.__dlopen_cstrs: 0x16e
-  __TEXT.__unwind_info: 0x2438
+  __TEXT.__unwind_info: 0x2480
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_superrefs: 0xd8
   __DATA_CONST.__objc_arraydata: 0x70
   __DATA_CONST.__got: 0x818
-  __AUTH_CONST.__const: 0x2460
-  __AUTH_CONST.__cfstring: 0xae40
+  __AUTH_CONST.__const: 0x24c0
+  __AUTH_CONST.__cfstring: 0xae80
   __AUTH_CONST.__objc_const: 0x3378
   __AUTH_CONST.__lazy_load_got: 0x8
   __AUTH_CONST.__objc_dictobj: 0x118
   __AUTH_CONST.__objc_intobj: 0xd8
   __AUTH_CONST.__auth_got: 0x0
   __AUTH.__objc_data: 0x438
+  __AUTH.__data: 0x28
   __DATA.__objc_ivar: 0x2c0
   __DATA.__data: 0x3b4
-  __DATA.__bss: 0x408
+  __DATA.__bss: 0x420
   __DATA.__common: 0x1d0
   __DATA_DIRTY.__objc_data: 0x578
-  __DATA_DIRTY.__bss: 0x6fc
+  __DATA_DIRTY.__bss: 0x714
   __DATA_DIRTY.__common: 0x60
   - /System/Library/Frameworks/CoreAudio.framework/Versions/A/CoreAudio
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 2797
-  Symbols:   5080
-  CStrings:  2975
+  Functions: 2824
+  Symbols:   5108
+  CStrings:  3004
 
Symbols:
+ _CFAbsoluteTimeGetCurrent
+ _FigRoutingManager_macOSCancelPendingNANRouteRestoreRetry
+ _FigRoutingManager_macOSClearNANRouteRestoreRetryIfPending
+ _FigRoutingManager_macOSIsNANRouteRestoreRetryPendingForEndpoint
+ _FigRoutingManager_macOSRetryNANRouteRestoreIfPending
+ _SystemConfigurationLibrary.sLib
+ _SystemConfigurationLibrary.sOnce
+ ___FigRoutingManager_macOSRetryNANRouteRestoreIfPending_block_invoke
+ ___FigRoutingManager_macOSRetryNANRouteRestoreIfPending_block_invoke_2
+ ___FigRoutingManager_macOSRetryNANRouteRestoreIfPending_block_invoke_3
+ ___SystemConfigurationLibrary_block_invoke
+ ___routingManager_attemptToRestoreNANRoute_block_invoke
+ ___routingManager_attemptToRestoreNANRoute_block_invoke_2
+ ___routingManager_pickNANEndpointAfterSettleDelay_block_invoke
+ ___routingManager_scheduleNANRouteRestoreAfterBootSettleDelay_block_invoke
+ _initSCDynamicStoreCopyConsoleUser
+ _initSCDynamicStoreCreate
+ _initSCDynamicStoreKeyCreateConsoleUser
+ _initSCDynamicStoreSetDispatchQueue
+ _initSCDynamicStoreSetNotificationKeys
+ _routingManager_consoleUserChangedCallback
+ _routingManager_consoleUserChangedCallback.hasHandledConsoleUserLogin
+ _routingManager_discoverAndCopyEndpointWithUID
+ _routingManager_isConsoleUserLoggedIn
+ _routingManager_pickNANEndpointAfterSettleDelay
+ _routingManager_restoreNANRouteIfApplicable
+ _softLinkSCDynamicStoreCopyConsoleUser
+ _softLinkSCDynamicStoreCreate
+ _softLinkSCDynamicStoreKeyCreateConsoleUser
+ _softLinkSCDynamicStoreSetDispatchQueue
+ _softLinkSCDynamicStoreSetNotificationKeys
- GCC_except_table31
- _routingContextUtilities_clearPersistedNANRouteUID
- _routingManager_saveNANRouteIfApplicable
CStrings:
+ "-FigRoutingManager_macOS- %s: Cancelled pending NAN route restore retry for UID=%{private}@ due to user-initiated pick"
+ "-FigRoutingManager_macOS- %s: Connect-stage failure on boot/wake NAN restore - scheduling retry in %.0fs (%.1fs elapsed, window=%.0fs) - Name=%{public}@"
+ "-FigRoutingManager_macOS- %s: Console user check - name=%{private}@, isLoggedIn=%{BOOL}u"
+ "-FigRoutingManager_macOS- %s: Console user logged in - scheduling NAN route restore after boot settle delay"
+ "-FigRoutingManager_macOS- %s: Endpoint=%{public}@ (Bluetooth) is already live for system audio - not restoring persisted NAN route UID=%{private}@"
+ "-FigRoutingManager_macOS- %s: Endpoint=%{public}@ is already live and NAN-connected (the persisted route) - arming retry in case it fails shortly - UID=%{private}@"
+ "-FigRoutingManager_macOS- %s: Endpoint=%{public}@ is already live for system audio but is not Bluetooth - still attempting to restore persisted NAN route UID=%{private}@"
+ "-FigRoutingManager_macOS- %s: Failed to create SCDynamicStore for console user watch - falling back to immediate settle delay"
+ "-FigRoutingManager_macOS- %s: NAN restore retry window elapsed (%.1fs since first attempt) and at least one retry completed - giving up"
+ "-FigRoutingManager_macOS- %s: No console user yet - waiting for login before attempting NAN route restore"
+ "-FigRoutingManager_macOS- %s: Retry: endpoint with UID %{private}@ not available from discovery, giving up"
+ "-MXSystemAudio_macOS- %s: Connected over NAN (WHA groupable) - persisting route for crash/reboot/sleep recovery - UID=%{private}@, Name=%{public}@"
+ "-MXSystemAudio_macOS- %s: Connected over NAN - persisting route for crash/reboot/sleep recovery - UID=%{private}@, Name=%{public}@"
+ "-MXSystemAudio_macOS- %s: Removed NAN endpoint (WHA groupable) from aggregate - clearing persisted NAN route"
+ "-MXSystemAudio_macOS- %s: Route-away from NAN endpoint (reason=%{public}@) - clearing persisted NAN route"
+ "/System/Library/Frameworks/SystemConfiguration.framework/SystemConfiguration"
+ "20:30:43"
+ "FigRoutingManager_macOSCancelPendingNANRouteRestoreRetry"
+ "FigRoutingManager_macOSRetryNANRouteRestoreIfPending"
+ "FigRoutingManager_macOSRetryNANRouteRestoreIfPending_block_invoke"
+ "FigRoutingManager_macOSRetryNANRouteRestoreIfPending_block_invoke_2"
+ "Nov 17 2026"
+ "PersistedNANRoute"
+ "SCDynamicStoreCopyConsoleUser"
+ "SCDynamicStoreCreate"
+ "SCDynamicStoreKeyCreateConsoleUser"
+ "SCDynamicStoreSetDispatchQueue"
+ "SCDynamicStoreSetNotificationKeys"
+ "com.apple.MediaExperience.NANRouteRestore"
+ "routingManager_attemptToRestoreNANRoute"
+ "routingManager_attemptToRestoreNANRoute_block_invoke"
+ "routingManager_consoleUserChangedCallback"
+ "routingManager_isConsoleUserLoggedIn"
+ "routingManager_pickNANEndpointAfterSettleDelay_block_invoke"
+ "routingManager_waitForConsoleUserThenRestoreNANRoute"
- "-FigRoutingManager_macOS- %s: Attempting to restore NAN route - UID=%{private}@, Name=%{public}@"
- "-FigRoutingManager_macOS- %s: No NAN endpoint to persist"
- "-FigRoutingManager_macOS- %s: Saving NAN route for sleep/wake recovery - UID=%{private}@, Name=%{public}@"
- "00:53:55"
- "Nov 10 2026"
- "routingManager_saveNANRouteIfApplicable"
```
