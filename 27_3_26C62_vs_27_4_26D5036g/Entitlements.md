## 🔑 Entitlements

### filesystem

### Shortcuts

> `/System/Applications/Shortcuts.app/Contents/MacOS/Shortcuts`

```diff

 		<string>com.apple.donotdisturb.service.non-launching</string>
 		<string>com.apple.email.maild</string>
 		<string>com.apple.feedbackd.centralized-feedback</string>
+		<string>com.apple.generativeexperiences.ExternalPartnerCredentialStorage</string>
 		<string>com.apple.generativeexperiences.ExternalProviderService</string>
 		<string>com.apple.generativeexperiences.ExternalProviderTCCManagingXPC</string>
 		<string>com.apple.generativeexperiences.availabilityService</string>

```
### AirDropUI

> `/System/Library/CoreServices/AirDropUI.app/Contents/MacOS/AirDropUI`

```diff

 	<true/>
 	<key>com.apple.private.messages.collaboration-initiate-send</key>
 	<true/>
+	<key>com.apple.private.network.socket-delegate</key>
+	<true/>
 	<key>com.apple.private.screentime-communication</key>
 	<true/>
 	<key>com.apple.private.security.restricted-application-groups</key>

```
### AirPlay Receiver

> `/System/Library/CoreServices/AirPlay Receiver.app/Contents/MacOS/AirPlay Receiver`

```diff

 	<array>
 		<string>preferences.plist</string>
 	</array>
+	<key>com.apple.accounts.appleaccount.fullaccess</key>
+	<true/>
 	<key>com.apple.airplay.allows-set-advertising-access-mode</key>
 	<true/>
 	<key>com.apple.airplay.receiver.mediaremote.services</key>

```
### AirPlayUIAgent

> `/System/Library/CoreServices/AirPlayUIAgent.app/Contents/MacOS/AirPlayUIAgent`

```diff

 	<true/>
 	<key>com.apple.private.SkyLight.screencapturedirect</key>
 	<true/>
+	<key>com.apple.private.mediaexperience.endpointuiagent.allow</key>
+	<true/>
 	<key>com.apple.private.screencapturekit.noprompt</key>
 	<true/>
 	<key>com.apple.private.screencapturekit.suppress-screen-indicator</key>

```
### ControlCenter

> `/System/Library/CoreServices/ControlCenter.app/Contents/MacOS/ControlCenter`

```diff

 		<string>com.apple.controlcenter.notifications.focus</string>
 		<string>com.apple.controlcenter.notifications.ring-light-tip</string>
 		<string>com.apple.controlcenter.notifications.video-reactions-tip</string>
+		<string>com.apple.controlcenter.notifications.sensor-denial</string>
 	</array>
 	<key>com.apple.private.usernotifications.forwarding</key>
 	<true/>

```
### Medical Imaging Calibrator

> `/System/Library/CoreServices/Medical Imaging Calibrator.app/Contents/MacOS/Medical Imaging Calibrator`

```diff

 	<true/>
 	<key>com.apple.private.iomfb.set-block-client-profile</key>
 	<string>iomfb_internal_tool</string>
+	<key>com.apple.private.menubar.visibility-restriction</key>
+	<true/>
 	<key>com.apple.private.security.disk-device-access</key>
 	<true/>
 	<key>com.apple.private.security.storage.os_eligibility.readonly</key>

```
### MenuBarAgent

> `/System/Library/CoreServices/MenuBarAgent.app/Contents/MacOS/MenuBarAgent`

```diff

 	<true/>
 	<key>com.apple.private.skylight.plugin-power</key>
 	<true/>
+	<key>com.apple.private.skylight.status-indicator-container</key>
+	<true/>
 	<key>com.apple.private.tcc.manager.get-identity-for-credential</key>
 	<true/>
 	<key>com.apple.private.windowmanager</key>

```
### TGOnDeviceInferenceProviderService

> `/System/Library/ExtensionKit/Extensions/TGOnDeviceInferenceProviderService.appex/Contents/MacOS/TGOnDeviceInferenceProviderService`

```diff

 		<string>H11ANEInDirectPathClient</string>
 		<string>IOSurfaceAcceleratorClient</string>
 		<string>ANEClientHintsUserClient</string>
+		<string>PVAIDeviceUserClient</string>
 	</array>
 	<key>com.apple.security.exception.mach-lookup.global-name</key>
 	<array>

 		<string>IOSurfaceRootUserClient</string>
 		<string>AGXDeviceUserClient</string>
 		<string>H11ANEInDirectPathClient</string>
+		<string>PVAIDeviceUserClient</string>
 		<string>IOSurfaceAcceleratorClient</string>
 	</array>
 	<key>com.apple.security.system-groups</key>

```
### spotlightknowledged

> `/System/Library/Frameworks/CoreSpotlight.framework/spotlightknowledged`

```diff

 					<key>mode</key>
 					<string>read-only</string>
 				</dict>
+				<key>Siri.ConversationRecap</key>
+				<dict>
+					<key>mode</key>
+					<string>read-only</string>
+				</dict>
 				<key>Siri.Transcript.Conversation</key>
 				<dict>
 					<key>mode</key>

```
### coreauthd

> `/System/Library/Frameworks/LocalAuthentication.framework/Support/coreauthd`

```diff

 	</array>
 	<key>com.apple.private.biometrickit.allow-match</key>
 	<true/>
+	<key>com.apple.private.darwin-notification.restrict-post.LocalAuthentication.ui.dismissed</key>
+	<true/>
+	<key>com.apple.private.darwin-notification.restrict-post.LocalAuthentication.ui.presented</key>
+	<true/>
 	<key>com.apple.private.hid.client.event-monitor</key>
 	<true/>
 	<key>com.apple.private.intelligenceplatform.client-identifier</key>

```
### translationd

> `/System/Library/Frameworks/Translation.framework/translationd`

```diff

 	<true/>
 	<key>com.apple.private.feedbacklogger</key>
 	<true/>
+	<key>com.apple.private.kernel.work-interval</key>
+	<true/>
 	<key>com.apple.private.network.socket-delegate</key>
 	<true/>
 	<key>com.apple.private.sandbox.profile:embedded</key>

 	</array>
 	<key>com.apple.private.security.storage.MobileAssetGenerativeModels</key>
 	<true/>
+	<key>com.apple.private.security.storage.os_eligibility.readonly</key>
+	<true/>
 	<key>com.apple.private.speech.synthesis.custom.voices.allow</key>
 	<true/>
 	<key>com.apple.security.application-groups</key>

 		<string>/System/Library/PreinstalledAssetsV2/RequiredByOs/com_apple_MobileAsset_UAF_FM_Overrides/</string>
 		<string>/System/Library/PreinstalledAssetsV2/RequiredByOs/com_apple_MobileAsset_UAF_Translation_MMAssets/</string>
 		<string>/private/var/mobile/Library/com.apple.modelcatalog/sideload/</string>
+		<string>/private/var/db/os_eligibility/eligibility.plist</string>
+		<string>/private/var/db/eligibilityd/eligibility.plist</string>
 	</array>
 	<key>com.apple.security.exception.files.home-relative-path.read-write</key>
 	<array>

```
### com.apple.iCloudHelper

> `/System/Library/PrivateFrameworks/AOSKit.framework/Versions/A/XPCServices/com.apple.iCloudHelper.xpc/Contents/MacOS/com.apple.iCloudHelper`

```diff

 <dict>
 	<key>com.apple.authkit.client.internal</key>
 	<true/>
+	<key>com.apple.cdp.statemachine</key>
+	<true/>
+	<key>com.apple.cdp.utility</key>
+	<true/>
 	<key>com.apple.icloud.findmydeviced.access</key>
 	<true/>
 	<key>com.apple.private.AuthorizationServices</key>

```
### com.apple.iCloudHelper

> `/System/Library/PrivateFrameworks/AOSKit.framework/Versions/Current/XPCServices/com.apple.iCloudHelper.xpc/Contents/MacOS/com.apple.iCloudHelper`

```diff

 <dict>
 	<key>com.apple.authkit.client.internal</key>
 	<true/>
+	<key>com.apple.cdp.statemachine</key>
+	<true/>
+	<key>com.apple.cdp.utility</key>
+	<true/>
 	<key>com.apple.icloud.findmydeviced.access</key>
 	<true/>
 	<key>com.apple.private.AuthorizationServices</key>

```
### amsaccountsd

> `/System/Library/PrivateFrameworks/AppleMediaServices.framework/Versions/A/Resources/amsaccountsd`

```diff

 	<array>
 		<string>com.apple.applemediaservices.multiuser</string>
 		<string>com.apple.applemediaservices.multiuser.qa</string>
+		<string>com.apple.ist.aml.ageassurance</string>
 	</array>
 	<key>com.apple.developer.icloud-services</key>
 	<array>

 	<true/>
 	<key>com.apple.private.cfnetwork.har-capture-amp</key>
 	<true/>
+	<key>com.apple.private.cloudkit.buddyAccess</key>
+	<true/>
 	<key>com.apple.private.cloudkit.masquerade</key>
 	<true/>
 	<key>com.apple.private.cloudkit.serviceNameForContainerMap</key>

```
### amsaccountsd

> `/System/Library/PrivateFrameworks/AppleMediaServices.framework/Versions/Current/Resources/amsaccountsd`

```diff

 	<array>
 		<string>com.apple.applemediaservices.multiuser</string>
 		<string>com.apple.applemediaservices.multiuser.qa</string>
+		<string>com.apple.ist.aml.ageassurance</string>
 	</array>
 	<key>com.apple.developer.icloud-services</key>
 	<array>

 	<true/>
 	<key>com.apple.private.cfnetwork.har-capture-amp</key>
 	<true/>
+	<key>com.apple.private.cloudkit.buddyAccess</key>
+	<true/>
 	<key>com.apple.private.cloudkit.masquerade</key>
 	<true/>
 	<key>com.apple.private.cloudkit.serviceNameForContainerMap</key>

```
### akd

> `/System/Library/PrivateFrameworks/AuthKit.framework/Versions/A/Support/akd`

```diff

 	<true/>
 	<key>com.apple.cdp.statemachine</key>
 	<true/>
+	<key>com.apple.cdp.telemetry</key>
+	<true/>
 	<key>com.apple.cdp.utility</key>
 	<true/>
 	<key>com.apple.cdp.walrus</key>

 		<string>com.apple.AuthKit.AgeRangeSettingsCache</string>
 		<string>com.apple.AuthKit</string>
 	</array>
+	<key>com.apple.security.hardened-process</key>
+	<true/>
+	<key>com.apple.security.hardened-process.checked-allocations</key>
+	<true/>
+	<key>com.apple.security.hardened-process.checked-allocations.soft-mode</key>
+	<true/>
 	<key>com.apple.security.iokit-user-client-class</key>
 	<array>
 		<string>AvpFairPlayUserClient</string>

```
### CategoriesService

> `/System/Library/PrivateFrameworks/Categories.framework/Versions/A/XPCServices/CategoriesService.xpc/Contents/MacOS/CategoriesService`

```diff

 	<true/>
 	<key>fairplay-client</key>
 	<string>511712240</string>
+	<key>keychain-access-groups</key>
+	<array>
+		<string>apple</string>
+	</array>
 </dict>
 </plist>
 

```
### CategoriesService

> `/System/Library/PrivateFrameworks/Categories.framework/Versions/Current/XPCServices/CategoriesService.xpc/Contents/MacOS/CategoriesService`

```diff

 	<true/>
 	<key>fairplay-client</key>
 	<string>511712240</string>
+	<key>keychain-access-groups</key>
+	<array>
+		<string>apple</string>
+	</array>
 </dict>
 </plist>
 

```
### com.apple.sbd

> `/System/Library/PrivateFrameworks/CloudServices.framework/Helpers/com.apple.sbd`

```diff

 	<true/>
 	<key>com.apple.keystore.keybag.load</key>
 	<true/>
+	<key>com.apple.private.darwin-notification.restrict-post.EscrowSecurityAlert.reset</key>
+	<true/>
 	<key>com.apple.private.escrow-update</key>
 	<true/>
 	<key>com.apple.private.iaaccounts</key>

```
### corespeechd

> `/System/Library/PrivateFrameworks/CoreSpeech.framework/corespeechd`

```diff

 	<true/>
 	<key>com.apple.managedconfiguration.profiled.profile-list-read</key>
 	<true/>
+	<key>com.apple.mediaremote.virtual-voice-input</key>
+	<true/>
 	<key>com.apple.nano.nanoregistry.generalaccess</key>
 	<true/>
 	<key>com.apple.private.CacheDelete</key>

```
### corespeechd_system

> `/System/Library/PrivateFrameworks/CoreSpeech.framework/corespeechd_system`

```diff

 	<true/>
 	<key>com.apple.assistant.analytics</key>
 	<true/>
+	<key>com.apple.assistant.audio-session-assertion</key>
+	<true/>
 	<key>com.apple.assistant.client</key>
 	<true/>
 	<key>com.apple.assistant.dictation</key>

 	<true/>
 	<key>com.apple.managedconfiguration.profiled.profile-list-read</key>
 	<true/>
+	<key>com.apple.mediaremote.virtual-voice-input</key>
+	<true/>
 	<key>com.apple.mkb.usersession.info</key>
 	<true/>
 	<key>com.apple.nano.nanoregistry.generalaccess</key>

 		<string>com.apple.corespeech.mockremoteplugin.xpc</string>
 		<string>com.apple.systemstatus.activityattribution</string>
 		<string>com.apple.assistant.multiuser.service</string>
+		<string>com.apple.assistant.audio-session-assertion</string>
 		<string>com.apple.callkit.callcontrollerhost</string>
 		<string>com.apple.siri.morphunassetsupdaterd</string>
 		<string>com.apple.homehubd.manage</string>

```
### suggestd

> `/System/Library/PrivateFrameworks/CoreSuggestions.framework/Versions/A/Support/suggestd`

```diff

 		<string>handleMap</string>
 		<string>hasAssociationSubgraph</string>
 	</array>
+	<key>com.apple.private.intents.delivery</key>
+	<true/>
 	<key>com.apple.private.network.socket-delegate</key>
 	<true/>
 	<key>com.apple.private.reversetemplated</key>

```

### 🆕 IDSDiagnosticExtension

> `/System/Library/PrivateFrameworks/DiagnosticExtensions.framework/PlugIns/IDSDiagnosticExtension.appex/Contents/MacOS/IDSDiagnosticExtension`

- No entitlements *(yet)*

### 🆕 GameTestIndicator

> `/System/Library/PrivateFrameworks/Ecosystem.framework/Support/GameTestIndicator`

- No entitlements *(yet)*
### mediaremoted

> `/System/Library/PrivateFrameworks/MediaRemote.framework/Support/mediaremoted`

```diff

 	<array>
 		<string>NULL/DeviceName</string>
 	</array>
+	<key>com.apple.private.mediaexperience.endpointuiagent.allow</key>
+	<true/>
 	<key>com.apple.private.mediaexperience.personallyidentifiableinformation.allow</key>
 	<true/>
 	<key>com.apple.private.musicd.client</key>

```
### callservicesd

> `/System/Library/PrivateFrameworks/TelephonyUtilities.framework/callservicesd`

```diff

 	<key>com.apple.private.ids.messaging</key>
 	<array>
 		<string>com.apple.private.alloy.facetime.multi</string>
-		<string>com.apple.private.alloy.gftaastest.communication</string>
 		<string>com.apple.private.alloy.facetime.video</string>
 		<string>com.apple.private.alloy.facetime.lp</string>
 		<string>com.apple.private.alloy.phonecontinuity</string>

 	<key>com.apple.private.ids.messaging.high-priority</key>
 	<array>
 		<string>com.apple.private.alloy.facetime.multi</string>
-		<string>com.apple.private.alloy.gftaastest.communication</string>
 		<string>com.apple.private.alloy.facetime.video</string>
 		<string>com.apple.private.alloy.facetime.lp</string>
 		<string>com.apple.private.alloy.phonecontinuity</string>

 	</array>
 	<key>com.apple.private.ids.registration</key>
 	<array>
-		<string>com.apple.private.alloy.gftaastest.communication</string>
 		<string>com.apple.private.alloy.facetime.multi</string>
 		<string>com.apple.private.alloy.facetime.sync</string>
 	</array>

 	<key>com.apple.private.ids.self-session</key>
 	<array>
 		<string>com.apple.private.alloy.facetime.multi</string>
-		<string>com.apple.private.alloy.gftaastest.communication</string>
 		<string>com.apple.private.alloy.phonecontinuity</string>
 		<string>com.apple.private.alloy.phonecontinuity.ping</string>
 		<string>com.apple.private.alloy.facetime.video</string>

 	<key>com.apple.private.ids.session</key>
 	<array>
 		<string>com.apple.private.alloy.facetime.multi</string>
-		<string>com.apple.private.alloy.gftaastest.communication</string>
 		<string>com.apple.private.alloy.phonecontinuity</string>
 		<string>com.apple.private.alloy.phonecontinuity.ping</string>
 		<string>com.apple.private.alloy.facetime.video</string>

 	<key>com.apple.private.ids.session-private</key>
 	<array>
 		<string>com.apple.private.alloy.facetime.multi</string>
-		<string>com.apple.private.alloy.gftaastest.communication</string>
 		<string>com.apple.private.alloy.phonecontinuity</string>
 		<string>com.apple.private.alloy.phonecontinuity.ping</string>
 		<string>com.apple.private.alloy.facetime.video</string>

```
### useractivityd

> `/System/Library/PrivateFrameworks/UserActivity.framework/Agents/useractivityd`

```diff

 		<string>com.apple.tccd</string>
 		<string>com.apple.tccd.system</string>
 	</array>
+	<key>com.apple.security.hardened-process</key>
+	<true/>
+	<key>com.apple.security.hardened-process.checked-allocations</key>
+	<true/>
+	<key>com.apple.security.hardened-process.checked-allocations.soft-mode</key>
+	<true/>
 	<key>com.apple.security.temporary-exception.iokit-user-client-class</key>
 	<array>
 		<string>IOUserUserClient</string>

```
### ShortcutsIntents

> `/System/Library/PrivateFrameworks/WorkflowKit.framework/PlugIns/ShortcutsIntents.appex/Contents/MacOS/ShortcutsIntents`

```diff

 		<string>com.apple.donotdisturb.service</string>
 		<string>com.apple.donotdisturb.service.non-launching</string>
 		<string>com.apple.frontboard.systemappservices</string>
+		<string>com.apple.generativeexperiences.ExternalPartnerCredentialStorage</string>
 		<string>com.apple.generativeexperiences.ExternalProviderService</string>
 		<string>com.apple.generativeexperiences.ExternalProviderTCCManagingXPC</string>
 		<string>com.apple.generativeexperiences.availabilityService</string>

```
### BackgroundShortcutRunner

> `/System/Library/PrivateFrameworks/WorkflowKit.framework/XPCServices/BackgroundShortcutRunner.xpc/Contents/MacOS/BackgroundShortcutRunner`

```diff

 		<string>com.apple.coremedia.routediscoverer.xpc</string>
 		<string>com.apple.coremedia.routingcontext.xpc</string>
 		<string>com.apple.coremedia.volumecontroller.xpc</string>
+		<string>com.apple.generativeexperiences.ExternalPartnerCredentialStorage</string>
 		<string>com.apple.generativeexperiences.ExternalProviderService</string>
 		<string>com.apple.generativeexperiences.ExternalProviderTCCManagingXPC</string>
 		<string>com.apple.generativeexperiences.availabilityService</string>

```
### StickersUltraExtension

> `/System/iOSSupport/System/Library/PrivateFrameworks/AvatarUI.framework/PlugIns/StickersUltraExtension.appex/Contents/MacOS/StickersUltraExtension`

```diff

 	<true/>
 	<key>com.apple.private.hid.client.event-monitor</key>
 	<true/>
+	<key>com.apple.private.security.storage.os_eligibility.readonly</key>
+	<true/>
 	<key>com.apple.private.stickers</key>
 	<true/>
 	<key>com.apple.private.tcc.allow</key>

 	</array>
 	<key>com.apple.security.app-sandbox</key>
 	<true/>
+	<key>com.apple.security.temporary-exception.files.absolute-path.read-only</key>
+	<array>
+		<string>/private/var/db/os_eligibility/eligibility.plist</string>
+		<string>/private/var/db/eligibilityd/eligibility.plist</string>
+	</array>
 	<key>com.apple.security.temporary-exception.files.home-relative-path.read-write</key>
 	<array>
 		<string>/Library/Application Support/Animoji/</string>

```
### AddShortcutExtension

> `/System/iOSSupport/System/Library/PrivateFrameworks/WorkflowUI.framework/PlugIns/AddShortcutExtension.appex/Contents/MacOS/AddShortcutExtension`

```diff

 		<string>com.apple.donotdisturb.service</string>
 		<string>com.apple.donotdisturb.service.non-launching</string>
 		<string>com.apple.feedbackd.centralized-feedback</string>
+		<string>com.apple.generativeexperiences.ExternalPartnerCredentialStorage</string>
 		<string>com.apple.generativeexperiences.ExternalProviderService</string>
 		<string>com.apple.generativeexperiences.ExternalProviderTCCManagingXPC</string>
 		<string>com.apple.homed.xpc</string>

```
### CatalystContentExtension

> `/System/iOSSupport/System/Library/PrivateFrameworks/WorkflowUI.framework/PlugIns/CatalystContentExtension.appex/Contents/MacOS/CatalystContentExtension`

```diff

 		<string>com.apple.donotdisturb.service</string>
 		<string>com.apple.donotdisturb.service.non-launching</string>
 		<string>com.apple.feedbackd.centralized-feedback</string>
+		<string>com.apple.generativeexperiences.ExternalPartnerCredentialStorage</string>
 		<string>com.apple.generativeexperiences.ExternalProviderService</string>
 		<string>com.apple.generativeexperiences.ExternalProviderTCCManagingXPC</string>
 		<string>com.apple.homed.xpc</string>

```
### WidgetConfigurationExtension

> `/System/iOSSupport/System/Library/PrivateFrameworks/WorkflowUI.framework/PlugIns/WidgetConfigurationExtension.appex/Contents/MacOS/WidgetConfigurationExtension`

```diff

 	</array>
 	<key>com.apple.security.temporary-exception.mach-lookup.global-name</key>
 	<array>
+		<string>com.apple.generativeexperiences.ExternalPartnerCredentialStorage</string>
 		<string>com.apple.generativeexperiences.ExternalProviderService</string>
 		<string>com.apple.generativeexperiences.ExternalProviderTCCManagingXPC</string>
 		<string>com.apple.linkd.autoShortcut</string>

```

### 🆕 game-mode-detect

> `/usr/bin/game-mode-detect`

- No entitlements *(yet)*

### 🆕 game-test-tool

> `/usr/bin/game-test-tool`

- No entitlements *(yet)*

### 🆕 ipsec_cfgctl

> `/usr/bin/ipsec_cfgctl`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>com.apple.private.IORDMACMUC</key>
	<true/>
	<key>com.apple.private.IORDMAFamilyUC</key>
	<true/>
	<key>com.apple.security.iokit-user-client-class</key>
	<array>
		<string>IORDMAFamilyUC</string>
	</array>
</dict>
</plist>

```

### 🆕 mlnx_qos

> `/usr/bin/mlnx_qos`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>com.apple.private.IORDMACMUC</key>
	<true/>
	<key>com.apple.private.IORDMAFamilyUC</key>
	<true/>
	<key>com.apple.security.iokit-user-client-class</key>
	<array>
		<string>IORDMAFamilyUC</string>
	</array>
</dict>
</plist>

```
### PowerUIAgent

> `/usr/libexec/PowerUIAgent`

```diff

 		<string>com.apple.gridDataServices</string>
 		<string>com.apple.powerui.chargingawarenessnotifications</string>
 	</array>
+	<key>com.apple.security.hardened-process</key>
+	<true/>
+	<key>com.apple.security.hardened-process.checked-allocations</key>
+	<true/>
+	<key>com.apple.security.hardened-process.checked-allocations.soft-mode</key>
+	<true/>
 	<key>com.apple.security.iokit-user-client-class</key>
 	<array>
 		<string>AGXDeviceUserClient</string>

```
### assessmentagent

> `/usr/libexec/assessmentagent`

```diff

 	<true/>
 	<key>com.apple.private.managedclient.configurationprofiles.installsource</key>
 	<string>AutomaticAssessmentConfiguration</string>
+	<key>com.apple.private.menubar.visibility-restriction</key>
+	<true/>
 	<key>com.apple.private.nehelper.privileged</key>
 	<true/>
 	<key>com.apple.private.networkserviceproxy</key>

```
### audiomxd

> `/usr/libexec/audiomxd`

```diff

 	<true/>
 	<key>com.apple.private.audio.orchestration.historicalaudiod</key>
 	<true/>
+	<key>com.apple.private.audio.process-volume-control</key>
+	<true/>
 	<key>com.apple.private.exclaves.conclave-host</key>
 	<true/>
 	<key>com.apple.private.exclaves.kernel-domain</key>

 		<string>kern.exclaves_status</string>
 		<string>kern.task_conclave</string>
 	</array>
+	<key>com.apple.systemstatus.publisher.domains</key>
+	<array>
+		<string>media</string>
+	</array>
 </dict>
 </plist>
 

```

### 🆕 corepersonalizationd

> `/usr/libexec/corepersonalizationd`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>com.apple.application-identifier</key>
	<string>com.apple.CorePersonalization.corepersonalizationd</string>
	<key>com.apple.developer.healthkit</key>
	<true/>
	<key>com.apple.modelmanager.inference</key>
	<true/>
	<key>com.apple.private.agentmanager.client.registration</key>
	<true/>
	<key>com.apple.private.biome.read-write</key>
	<array>
		<string>AppleIntelligence.Reporting.Invocation.Step</string>
		<string>GenerativeModels.GenerativeFunctions.Instrumentation</string>
		<string>GenerativeModels.GenerativeFunctions.Events</string>
		<string>GenerativeModels.GenerativeFunctions.ModelIO</string>
	</array>
	<key>com.apple.private.generativesearch.client.index</key>
	<true/>
	<key>com.apple.private.generativesearch.client.search</key>
	<true/>
	<key>com.apple.private.healthkit</key>
	<true/>
	<key>com.apple.private.healthkit.key-value.local.read-write</key>
	<array>
		<string>com.apple.private.health.healthplans.featureStatus</string>
	</array>
	<key>com.apple.private.intelligenceplatform.use-cases</key>
	<dict>
		<key>com.apple.corepersonalization</key>
		<dict>
			<key>Search</key>
			<array>
				<string>AutofillExtraction</string>
				<string>Calendar</string>
				<string>Contact</string>
				<string>ExplicitMemory</string>
				<string>FrequentLocation</string>
				<string>Global</string>
				<string>NameInsight</string>
				<string>Mail</string>
				<string>Message</string>
				<string>NLPObservation</string>
				<string>Note</string>
				<string>Reminder</string>
				<string>RoutineHabit</string>
				<string>SensedContextEvent</string>
				<string>SensedContextAugmentedEvent</string>
				<string>SensedContextPattern</string>
				<string>SensedContextPerson</string>
				<string>SensedContextPlace</string>
				<string>SiriTranscript</string>
				<string>SiriTranscriptConversation</string>
				<string>Summary</string>
				<string>UserActivity</string>
				<string>HealthSummary</string>
				<string>FitnessActivityRings</string>
				<string>FitnessMindfulSession</string>
				<string>FitnessWorkout</string>
				<string>HealthCategorySample</string>
				<string>HealthCharacteristics</string>
				<string>HealthClassification</string>
				<string>HealthStatistics</string>
				<string>HealthSleepDaySummary</string>
				<string>HealthStateOfMindSample</string>
				<string>HealthOvernightVitalsSummary</string>
			</array>
			<key>Sets</key>
			<dict>
				<key>App.Intents.IndexedEntity</key>
				<dict>
					<key>mode</key>
					<string>read-only</string>
				</dict>
				<key>Cascade.CachedDocument</key>
				<dict>
					<key>mode</key>
					<string>read-only</string>
				</dict>
			</dict>
		</dict>
		<key>com.apple.generativelearningplatform.cascade</key>
		<dict>
			<key>Sets</key>
			<dict>
				<key>CorePersonalization.EchoRecord</key>
				<dict>
					<key>mode</key>
					<string>read-write</string>
				</dict>
				<key>CorePersonalization.SummarizationRecord</key>
				<dict>
					<key>mode</key>
					<string>read-write</string>
				</dict>
				<key>GenerativeLearningPlatform.Insight</key>
				<dict>
					<key>mode</key>
					<string>read-write</string>
				</dict>
			</dict>
		</dict>
		<key>com.apple.generativelearningplatform.cascade.healthmeasurement</key>
		<dict>
			<key>Sets</key>
			<dict>
				<key>Fitness.ActivityRings</key>
				<dict>
					<key>mode</key>
					<string>read-only</string>
				</dict>
				<key>Fitness.MindfulSession</key>
				<dict>
					<key>mode</key>
					<string>read-only</string>
				</dict>
				<key>Fitness.Workout</key>
				<dict>
					<key>mode</key>
					<string>read-only</string>
				</dict>
				<key>Health.Measurement</key>
				<dict>
					<key>mode</key>
					<string>read-only</string>
				</dict>
			</dict>
		</dict>
		<key>com.apple.generativelearningplatform.cascade.sensedcontextevent</key>
		<dict>
			<key>Sets</key>
			<dict>
				<key>SensedUserContext.Event</key>
				<dict>
					<key>mode</key>
					<string>read-only</string>
				</dict>
			</dict>
		</dict>
		<key>com.apple.generativelearningplatform.cascade.sensedcontexteventenriched</key>
		<dict>
			<key>Sets</key>
			<dict>
				<key>SensedUserContext.EventEnriched</key>
				<dict>
					<key>mode</key>
					<string>read-write</string>
				</dict>
			</dict>
		</dict>
		<key>com.apple.generativelearningplatform.cascade.sensedcontextpattern</key>
		<dict>
			<key>Sets</key>
			<dict>
				<key>SensedUserContext.Pattern</key>
				<dict>
					<key>mode</key>
					<string>read-only</string>
				</dict>
			</dict>
		</dict>
		<key>com.apple.generativelearningplatform.cascade.sensedcontextperson</key>
		<dict>
			<key>Sets</key>
			<dict>
				<key>SensedUserContext.Person</key>
				<dict>
					<key>mode</key>
					<string>read-only</string>
				</dict>
			</dict>
		</dict>
		<key>com.apple.generativelearningplatform.cascade.sensedcontextplace</key>
		<dict>
			<key>Sets</key>
			<dict>
				<key>SensedUserContext.Place</key>
				<dict>
					<key>mode</key>
					<string>read-only</string>
				</dict>
			</dict>
		</dict>
	</dict>
	<key>com.apple.private.sandbox.profile:embedded</key>
	<string>temporary-sandbox</string>
	<key>com.apple.private.security.daemon-container</key>
	<true/>
	<key>com.apple.private.tcc.allow</key>
	<array>
		<string>kTCCServicePhotos</string>
		<string>kTCCServiceAddressBook</string>
	</array>
	<key>com.apple.security.exception.files.absolute-path.read-write</key>
	<array>
		<string>/private/var/mobile/Library/CorePersonalization/</string>
		<string>/tmp/com.apple.corepersonalization/</string>
	</array>
	<key>com.apple.security.exception.mach-lookup.global-name</key>
	<array>
		<string>com.apple.agentmanager.server.registration</string>
		<string>com.apple.modelcatalog.catalog</string>
		<string>com.apple.modelmanager</string>
		<string>com.apple.mediaanalysisd.service.public</string>
		<string>com.apple.generativesearch.server.search</string>
		<string>com.apple.contactsd</string>
		<string>com.apple.lsd.modifydb</string>
		<string>com.apple.biome.access.user</string>
		<string>com.apple.biome.access.system</string>
		<string>com.apple.biome.compute.source.user</string>
		<string>com.apple.SetStoreUpdateService</string>
		<string>com.apple.healthd.server</string>
	</array>
	<key>com.apple.security.exception.shared-preference.read-only</key>
	<array>
		<string>com.apple.health.shared</string>
	</array>
	<key>com.apple.security.network.client</key>
	<true/>
	<key>com.apple.security.ts.daemon-container</key>
	<true/>
	<key>com.apple.security.ts.tmpdir</key>
	<string>com.apple.corepersonalization</string>
</dict>
</plist>

```
### dasd

> `/usr/libexec/dasd`

```diff

 		<string>Media.NowPlaying</string>
 		<string>CarPlay.Connected</string>
 		<string>Device.Activity.Prediction</string>
+		<string>Device.Wireless.WiFi</string>
+		<string>Device.Wireless.AirplaneMode</string>
+		<string>Device.Wireless.CellularAvailabilityStatus</string>
+		<string>Device.Wireless.ConnectivityContext</string>
+		<string>App.LocationActivity</string>
 	</array>
 	<key>com.apple.private.biome.read-write</key>
 	<array>

 				<string>App.InFocus</string>
 			</array>
 		</dict>
+		<key>DuetActivitySchedulerDataCollection</key>
+		<dict>
+			<key>Streams</key>
+			<array>
+				<string>App.InFocus</string>
+				<string>App.LocationActivity</string>
+			</array>
+		</dict>
 		<key>DuetActivitySchedulerWidgetRefresh</key>
 		<dict>
 			<key>Streams</key>

```
### hybridsearchd

> `/usr/libexec/hybridsearchd`

```diff

 				</dict>
 			</dict>
 		</dict>
+		<key>com.apple.GenerativeSearch.SiriRecapDonationStore</key>
+		<dict>
+			<key>Sets</key>
+			<dict>
+				<key>Cascade.CachedDocument</key>
+				<dict>
+					<key>mode</key>
+					<string>read-only</string>
+				</dict>
+				<key>Siri.ConversationRecap</key>
+				<dict>
+					<key>mode</key>
+					<string>read-only</string>
+				</dict>
+			</dict>
+		</dict>
 		<key>com.apple.GenerativeSearch.SiriTranscriptConversationDonationStore</key>
 		<dict>
 			<key>Sets</key>

 				<string>Reminder</string>
 				<string>SiriTranscript</string>
 				<string>SiriTranscriptConversation</string>
+				<string>SiriRecap</string>
 				<string>MailSearchHistory</string>
 				<string>Summary</string>
 				<string>WritingAssistantProfile</string>

```

### 🆕 memoryanalyticsd

> `/usr/libexec/memoryanalyticsd`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>com.apple.accounts.appleaccount.fullaccess</key>
	<true/>
	<key>com.apple.application-identifier</key>
	<string>com.apple.memoryanalyticsd</string>
	<key>com.apple.diagnosticpipeline.request</key>
	<true/>
	<key>com.apple.private.AuthorizationServices</key>
	<array>
		<string>system.preferences.nvram</string>
	</array>
	<key>com.apple.private.osanalytics.defaults.allow </key>
	<true/>
	<key>com.apple.runningboard.process-state</key>
	<true/>
	<key>com.apple.security.system-groups</key>
	<array>
		<string>systemgroup.com.apple.ReportMemoryException</string>
		<string>systemgroup.com.apple.osanalytics</string>
	</array>
	<key>com.apple.system-task-ports.read</key>
	<true/>
	<key>com.apple.trial.client</key>
	<array>
		<string>MEMORY_ANALYSIS_MODEL_LOADING</string>
	</array>
	<key>keychain-access-groups</key>
	<array>
		<string>appleaccount</string>
	</array>
</dict>
</plist>

```
### runningboardd

> `/usr/libexec/runningboardd`

```diff

 		<string>com.apple.runningboardd</string>
 		<string>com.apple.coreos.fast</string>
 	</array>
+	<key>com.apple.security.hardened-process</key>
+	<true/>
+	<key>com.apple.security.hardened-process.checked-allocations</key>
+	<true/>
+	<key>com.apple.security.hardened-process.checked-allocations.soft-mode</key>
+	<true/>
 	<key>com.apple.spd.anypidmonitoring</key>
 	<true/>
 	<key>com.apple.tailspin.dump-output</key>

```
### spotlightknowledged.graph

> `/usr/libexec/spotlightknowledged.graph`

```diff

 					<key>mode</key>
 					<string>read-only</string>
 				</dict>
+				<key>Siri.ConversationRecap</key>
+				<dict>
+					<key>mode</key>
+					<string>read-only</string>
+				</dict>
 				<key>Siri.Transcript.Conversation</key>
 				<dict>
 					<key>mode</key>

```
### spotlightknowledged.importer

> `/usr/libexec/spotlightknowledged.importer`

```diff

 					<key>mode</key>
 					<string>read-only</string>
 				</dict>
+				<key>Siri.ConversationRecap</key>
+				<dict>
+					<key>mode</key>
+					<string>read-only</string>
+				</dict>
 				<key>Siri.Transcript.Conversation</key>
 				<dict>
 					<key>mode</key>

```
### spotlightknowledged.updater

> `/usr/libexec/spotlightknowledged.updater`

```diff

 					<key>mode</key>
 					<string>read-only</string>
 				</dict>
+				<key>Siri.ConversationRecap</key>
+				<dict>
+					<key>mode</key>
+					<string>read-only</string>
+				</dict>
 				<key>Siri.Transcript.Conversation</key>
 				<dict>
 					<key>mode</key>

```
### tailspind

> `/usr/libexec/tailspind`

```diff

 	<true/>
 	<key>com.apple.private.stackshot</key>
 	<true/>
+	<key>com.apple.private.vfs.file-leases</key>
+	<true/>
 	<key>com.apple.security.exception.mach-lookup.global-name</key>
 	<array>
 		<string>com.apple.powerexperienced.powermitigationsmanager.service</string>

```
### textunderstandingd

> `/usr/libexec/textunderstandingd`

```diff

 		<string>kTCCServicePhotos</string>
 		<string>kTCCServiceCalendar</string>
 	</array>
+	<key>com.apple.private.tcc.manager.access.read</key>
+	<array>
+		<string>kTCCServiceSiriAccess</string>
+	</array>
 	<key>com.apple.privatecloudcompute.knownRateLimits</key>
 	<true/>
 	<key>com.apple.proactive.PersonalizationPortrait.TextUnderstanding</key>

```
### BTLEServer

> `/usr/sbin/BTLEServer`

```diff

 	<true/>
 	<key>com.apple.private.CallHistory.read-write</key>
 	<true/>
+	<key>com.apple.private.accessories.transport-client</key>
+	<true/>
 	<key>com.apple.private.corespeech.xpc</key>
 	<true/>
 	<key>com.apple.private.corespeechd.activation</key>

```
### BTLEServerAgent

> `/usr/sbin/BTLEServerAgent`

```diff

 	<true/>
 	<key>com.apple.private.CallHistory.read-write</key>
 	<true/>
+	<key>com.apple.private.accessories.transport-client</key>
+	<true/>
 	<key>com.apple.private.corespeech.xpc</key>
 	<true/>
 	<key>com.apple.private.corespeechd.activation</key>

```
### screencapture

> `/usr/sbin/screencapture`

```diff

 	<array>
 		<string>group.com.apple.screencapture</string>
 	</array>
+	<key>com.apple.private.skylight.window-ignored-for-status-indicator-obscuring</key>
+	<true/>
 	<key>com.apple.private.tcc.allow</key>
 	<array>
 		<string>kTCCServicePostEvent</string>

```
### systemstats

> `/usr/sbin/systemstats`

```diff

 	<true/>
 	<key>com.apple.private.logging.stream</key>
 	<true/>
+	<key>com.apple.private.xpc.launchd.allowed-coalition-history</key>
+	<true/>
 	<key>com.apple.private.xpc.launchd.event-monitor</key>
 	<true/>
 	<key>com.apple.sysmond.client</key>

```
### usernoted

> `/usr/sbin/usernoted`

```diff

 	<array>
 		<string>kTCCServiceAddressBook</string>
 	</array>
+	<key>com.apple.private.usernotifications.response-delivery</key>
+	<true/>
 	<key>com.apple.security.application-groups</key>
 	<array>
 		<string>group.com.apple.usernoted</string>

```


