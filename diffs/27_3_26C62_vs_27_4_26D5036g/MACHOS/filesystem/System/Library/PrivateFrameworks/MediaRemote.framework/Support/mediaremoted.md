## mediaremoted

> `/System/Library/PrivateFrameworks/MediaRemote.framework/Support/mediaremoted`

### Sections with Same Size but Changed Content

- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_proto`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_doubleobj`
- `__DATA_CONST.__auth_got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-4026.340.1.0.0
-  __TEXT.__text: 0x3ae608
+4026.400.13.0.0
+  __TEXT.__text: 0x3afa9c
   __TEXT.__auth_stubs: 0x5d80
-  __TEXT.__objc_stubs: 0x23620
-  __TEXT.__objc_methlist: 0x1415c
-  __TEXT.__objc_methname: 0x3cb85
-  __TEXT.__cstring: 0x1aa6b
+  __TEXT.__objc_stubs: 0x23880
+  __TEXT.__objc_methlist: 0x141fc
+  __TEXT.__objc_methname: 0x3cf65
+  __TEXT.__cstring: 0x1b05b
   __TEXT.__objc_classname: 0x445b
-  __TEXT.__objc_methtype: 0x7618
-  __TEXT.__const: 0xf4c8
-  __TEXT.__gcc_except_tab: 0x5160
-  __TEXT.__oslogstring: 0x23578
+  __TEXT.__objc_methtype: 0x7668
+  __TEXT.__const: 0xf4d8
+  __TEXT.__gcc_except_tab: 0x4f70
+  __TEXT.__oslogstring: 0x23558
   __TEXT.__dlopen_cstrs: 0x11c
   __TEXT.__swift5_typeref: 0x4c21
   __TEXT.__swift5_capture: 0x3b84

   __TEXT.__swift5_proto: 0x94c
   __TEXT.__swift5_protos: 0x58
   __TEXT.__swift5_mpenum: 0x68
-  __TEXT.__unwind_info: 0xd9b8
-  __TEXT.__eh_frame: 0x4288
-  __DATA_CONST.__const: 0x18c28
-  __DATA_CONST.__cfstring: 0x104c0
+  __TEXT.__unwind_info: 0xd9f0
+  __TEXT.__eh_frame: 0x4300
+  __DATA_CONST.__const: 0x19078
+  __DATA_CONST.__cfstring: 0x10ce0
   __DATA_CONST.__objc_classlist: 0xa70
   __DATA_CONST.__objc_catlist: 0x70
   __DATA_CONST.__objc_protolist: 0x5c0

   __DATA_CONST.__objc_superrefs: 0x578
   __DATA_CONST.__objc_intobj: 0x6f0
   __DATA_CONST.__objc_arraydata: 0x250
-  __DATA_CONST.__objc_arrayobj: 0x138
+  __DATA_CONST.__objc_arrayobj: 0x168
   __DATA_CONST.__objc_doubleobj: 0x50
   __DATA_CONST.__auth_got: 0x2ed0
-  __DATA_CONST.__got: 0x2780
+  __DATA_CONST.__got: 0x2788
   __DATA_CONST.__auth_ptr: 0xd68
-  __DATA.__objc_const: 0x25a78
-  __DATA.__objc_selrefs: 0xb368
-  __DATA.__objc_ivar: 0x1648
+  __DATA.__objc_const: 0x25bb0
+  __DATA.__objc_selrefs: 0xb3f8
+  __DATA.__objc_ivar: 0x1668
   __DATA.__objc_data: 0x92a0
   __DATA.__data: 0xb0a8
-  __DATA.__bss: 0x11028
+  __DATA.__bss: 0x11048
   __DATA.__common: 0x458
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio
   - /System/Library/Frameworks/AVRouting.framework/Versions/A/AVRouting

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 15954
-  Symbols:   3048
-  CStrings:  14478
+  Functions: 15971
+  Symbols:   3049
+  CStrings:  14572
 
Symbols:
+ _MRAVEndpointCreateUniqueIdentifier
+ _SecTaskCreateWithAuditToken
+ _SecTaskGetCodeSignStatus
+ __MRActivePlayerPathDidChangeNotifyName
- _xpc_array_get_count
- _xpc_array_get_string
- _xpc_dictionary_get_array
CStrings:
+ "    reported implicit entitlements = %@\n"
+ "    reported missing entitlements = %@\n"
+ "%@ may only be called by mediaremoted"
+ "%@ requires entitlements 0x%lx; client has 0x%lx (explicit 0x%lx, implicit 0x%lx)"
+ "%@.notDaemon"
+ "0x%lx"
+ "@16@?0@\"MRAVConcreteOutputContext\"8"
+ "AQ"
+ "ActiveSystemEndpointAcquireAssertion"
+ "ActiveSystemEndpointReleaseAssertion"
+ "AddOutputDevicesToGroup"
+ "AdjustSystemVolume"
+ "AdjustSystemVolumeByStep"
+ "B32@0:8Q16@24"
+ "B48@0:8@16q24@32@40"
+ "ChangeVolumeIntent"
+ "ClearAllAVRoutePasswords"
+ "Client %{public}@ (pid %d) has entitlement %{public}s set to a non-true value; treating as not entitled."
+ "Client %{public}@ denied last playing date read for %{public}@ without entitlement."
+ "Client <%@> missing entitlement needed to pick route <%@> with command <%@>. Dropping source ID."
+ "Client: %@ is not entitled for NowPlaying access for: %@ (message: %@)"
+ "CollectClientDiagnostics"
+ "CollectDiagnostic"
+ "CreateDirectEndpointForDevices"
+ "CreateGroupWithDevices"
+ "CreateHostedEndpointForDevices"
+ "CriticalSectionRegisterMonitor"
+ "CriticalSectionTransition"
+ "CriticalSectionUnregisterMonitor"
+ "DeferredDisconnect"
+ "Failed to make endpoint due to nil contextID for devices: %{public}@"
+ "Failed to make endpoint due to unknown connectionType for groupLeader: %{public}@"
+ "GetActiveOrigin"
+ "GetActivePlayerPathsForLocalOrigin"
+ "GetActiveSystemEndpointUIDs"
+ "GetAirPlayStatus"
+ "GetApplicationActivity"
+ "GetAudioIntentData"
+ "GetAvailableOrigins"
+ "GetDeviceInfo"
+ "GetElectedPlayerPath"
+ "GetExternalDevice"
+ "GetHostedEndpointForDeviceUID"
+ "GetHostedRoutingXPCEndpoint"
+ "GetLiveAppEntityDonationsEnabled"
+ "GetOutputContextUID"
+ "GetPickedRouteHasVolumeControl"
+ "GetProactiveRecommendedPlayer"
+ "GetRecentAVOutputDeviceUIDs"
+ "GetSavedAVRoutePassword"
+ "GetSystemIsMuted"
+ "GetSystemVolume"
+ "GetVolumeCapabilitiesIntent"
+ "GetVolumeIntent"
+ "GroupDevicesAndSendCommand"
+ "JoinOutputDevicesWithUIDs"
+ "MigrateFromEndpointToEndpoint"
+ "MigrateFromEndpointToOutputDevices"
+ "MoveOutputDevicesToGroup"
+ "No outputContext with contextID=%{public}@ for local-hosted endpoint %{public}@"
+ "PauseOutputDeviceUIDs"
+ "PrepareGroupForPlayback"
+ "PresentRouteAuthorizationStatus"
+ "PromptForRouteAuthorization"
+ "RemoveFromParentGroup"
+ "RequestBless"
+ "ResetOutputContext"
+ "RestrictCommandClients"
+ "ResumeNowPlayingSession"
+ "SearchEndpointsForOutputDeviceUIDs"
+ "SearchEndpointsForRoutingContextUID"
+ "SelectSource"
+ "SendCommand.sourceID"
+ "SendCommandToEachEndpointContainingOutputDeviceUIDs"
+ "SendCommandToNewGroupContainingOutputDeviceUIDs"
+ "SessionPreloadCommand"
+ "SetNowPlayingAppOverride"
+ "SetOverriddenNowPlayingApp"
+ "SetPickedRoute"
+ "SetPickedRouteHasVolumeControl"
+ "SetRecentAVOutputDeviceUIDs"
+ "SetRouteDiscoveryMode"
+ "SetSystemIsMuted"
+ "SetSystemVolume"
+ "StopNowPlayingSession"
+ "T@\"MRAVConcreteOutputContext\",R,N"
+ "TriggerClusterErrorDialog"
+ "UnpickAirPlayRoutes"
+ "VirtualVoiceInput.notEntitled"
+ "VoiceDataReceived"
+ "[MRDAVOutputContextManager] Arbitrated reservedOutputContext conflict for %{public}@ reserved as %{public}@, chose %{public}@"
+ "[MRDAVOutputContextManager] OutputDevices %{public}@ found in %lu cached outputContexts %{public}@, AVOutputContext confirms %{public}@"
+ "[MRDGroupSessionServer] Rejecting GroupSession message %llu from non-permitted client %@."
+ "[MRDHostedExternalDeviceManager] Deferring undiscoverable disconnect of hostedExternalDevice=%{public}@ (behavior=%{public}@, undiscoverable for %.2lfs)"
+ "[MRDHostedExternalDeviceManager] Promoting hostedExternalDevice=%{public}@ back to discoverable after %.2lfs of deferred disconnect"
+ "[MRDHostedExternalDeviceManager] Reaping hostedExternalDevice=%{public}@ undiscoverable for %.2lfs even though it requested %{public}@"
+ "[MRDMediaRemoteClient] %{public}@ was denied %{public}@ (operation = %{public}@); it is missing the entitlement"
+ "[MRDMediaRemoteClient] %{public}@ was denied %{public}@; only mediaremoted may call it"
+ "[MRDMediaRemoteClient] %{public}@ was granted %{public}@ only because it is a trusted Apple client (operation = %{public}@); it should adopt the entitlement"
+ "[MRDUIServer] Rejecting UI endpoint message from non-entitled client %@."
+ "[VirtualAudioInputServer] Client %{public}@ is not entitled to send virtual voice input message %llu; dropping."
+ "_activePlayerPathForPublishing"
+ "_clientIsEntitledForUIControl:"
+ "_explicitEntitlements"
+ "_grantEntitlements:forEntitlement:token:trustedFallback:"
+ "_implicitEntitlements"
+ "_lastPublishedActivePlayerPath"
+ "_onQueue_scheduleUndiscoverableReevaluation"
+ "_onSerialQueue_resolveMatchingOutputContexts:forDeviceUIDs:"
+ "_publishedActivePlayerPathLock"
+ "_redactedNotificationUserInfo:"
+ "_reportEntitlements:source:operation:"
+ "_reportedImplicitEntitlements"
+ "_reportedMissingEntitlements"
+ "_shouldDeferUndiscoverableDisconnectForHostedExternalDevice:behavior:endpointIdentifier:now:"
+ "_undiscoverableReevaluationScheduled"
+ "_undiscoverableSinceDates"
+ "_validateResult:forClient:message:"
+ "com.apple.mediaremote.entitlement_check"
+ "com.apple.mobilesafari"
+ "com.apple.safari"
+ "com.apple.webkit."
+ "com.apple.webkit.gpu"
+ "connectionTypeForDesignatedGroupLeader:"
+ "disconnectUndiscoverableEndpoints:deferredDisconnects:"
+ "entitlement"
+ "explicitEntitlements"
+ "implicit"
+ "implicitEntitlements"
+ "initWithDesignatedGroupLeader:outputDevices:groupIDOverride:"
+ "initWithDesignatedGroupLeader:outputDevices:groupIDOverride:connectionType:"
+ "isEntitledFor:operation:"
+ "localHostedOutputContext"
+ "missing"
+ "mr_containsAVOutputDeviceWithUIDs:inOutputContext:"
+ "mr_containsOutputDeviceWithUIDs:"
+ "operation"
+ "orderedSet"
+ "outputContextWithContextID:"
+ "queryPlayerPath:forClient:message:"
+ "require_platform_binary_for_apple_bundle_id"
+ "substringFromIndex:"
+ "undiscoverableBehavior"
+ "v40@0:8Q16q24@32"
+ "v44@0:8Q16r*24^{?=[8I]}32B40"
+ "| "
+ "\xf0\xd1"
- "%{public}@ is requesting to resolve playerPath %{public}@ -> %{public}@"
- "AddOutputDevicesToGroup.notEntitled"
- "AdjustSystemVolume.notEntitled"
- "AdjustSystemVolumeByStep.notEntitled"
- "ClearAllAVRoutePasswords.notEntitled"
- "Client %{public}@ attempted to add output devices to group without entitlement; ignoring."
- "Client %{public}@ attempted to adjust system volume without entitlement; ignoring."
- "Client %{public}@ attempted to clear AV route passwords without entitlement; ignoring."
- "Client %{public}@ attempted to collect client diagnostics without entitlement; ignoring."
- "Client %{public}@ attempted to collect diagnostics without entitlement; ignoring."
- "Client %{public}@ attempted to get saved AV route password without entitlement; ignoring."
- "Client %{public}@ attempted to get system mute state without entitlement; ignoring."
- "Client %{public}@ attempted to get system volume without entitlement; ignoring."
- "Client %{public}@ attempted to get volume capabilities without entitlement; ignoring."
- "Client %{public}@ attempted to modify output context without entitlement; ignoring."
- "Client %{public}@ attempted to move output devices to group without entitlement; ignoring."
- "Client %{public}@ attempted to set discovery mode without entitlement; ignoring."
- "Client %{public}@ attempted to set picked route without entitlement; ignoring."
- "Client %{public}@ attempted to set system mute without entitlement; ignoring."
- "Client %{public}@ attempted to set system volume without entitlement; ignoring."
- "Client %{public}@ attempted to set volume capabilities without entitlement; ignoring."
- "Client: %@ is not entitled for NowPlaying access for: %@"
- "GetPickedRouteHasVolumeControl.notEntitled"
- "GetSavedAVRoutePassword.notEntitled"
- "GetSystemIsMuted.notEntitled"
- "GetSystemVolume.notEntitled"
- "Ignoring makeExternalDeviceForEndpoint=%{public}@ because groupContextID mismatch with contextID: %{public}@ != %{public}@"
- "ModifyOutputContext.notEntitled"
- "MoveOutputDevicesToGroup.notEntitled"
- "Refusing to handle GetLiveAppEntityDonationsEnabledMessage from unentitled client: %@"
- "SetPickedRoute.notEntitled"
- "SetPickedRouteHasVolumeControl.notEntitled"
- "SetRouteDiscoveryMode.notEntitled"
- "SetSystemIsMuted.notEntitled"
- "SetSystemVolume.notEntitled"
- "Tried to restrict command clients without entitlement. Ignoring."
- "VoiceDataReceived.notEntitled"
- "[VirtualAudioInputServer] Client %{public}@ attempted to send voice data without entitlement; dropping."
- "_validateResult:forClient:"
- "com.apple.AssistantServices"
- "com.apple.PairingManager"
- "com.apple.PairingManager.Read"
- "com.apple.PairingManager.RemovePeer"
- "com.apple.PairingManager.Write"
- "com.apple.lskdd"
- "com.apple.security.exception.mach-lookup.global-name"
- "disconnectUndiscoverableEndpoints:"
- "disconnectWhenUndiscoverable"
- "dropped request for critical section transition. client missing proper entitlement"
- "initWithDesignatedGroupLeader:outputDevices:preferredSuffix:"
- "initWithDesignatedGroupLeader:outputDevices:preferredSuffix:connectionType:"
- "supportsNativeThirdPartyApps"
- "\xf0\x91"
```
