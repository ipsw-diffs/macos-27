## 🔑 Entitlements

### filesystem

### intelligencecontextd

> `/System/Library/PrivateFrameworks/IntelligenceFlowContextRuntime.framework/Versions/A/intelligencecontextd`

```diff

 		<string>private-controller-api</string>
 		<string>private-provider-api</string>
 	</array>
+	<key>com.apple.developer.homekit</key>
+	<true/>
 	<key>com.apple.frontboard.launchapplications</key>
 	<true/>
 	<key>com.apple.frontboardservices.display-layout-monitor</key>

 	<true/>
 	<key>com.apple.private.dmd.policy</key>
 	<true/>
+	<key>com.apple.private.homekit</key>
+	<true/>
 	<key>com.apple.private.intelligenceplatform.use-cases</key>
 	<dict>
 		<key>ContextRetrieval</key>

```
### tccd

> `/System/Library/PrivateFrameworks/TCC.framework/Support/tccd`

```diff

 <dict>
 	<key>com.apple.fileprovider.acl-read</key>
 	<true/>
+	<key>com.apple.private.accessibility.visuals</key>
+	<true/>
+	<key>com.apple.private.assets.accessible-asset-types</key>
+	<array>
+		<string>com.apple.MobileAsset.TCC.SubjectLists</string>
+	</array>
 	<key>com.apple.private.coreservices.canmaplsdatabase</key>
 	<true/>
 	<key>com.apple.private.endpoint-security.submit.tcc</key>

```
### AXVisualSupportAgent

> `/System/Library/PrivateFrameworks/UniversalAccess.framework/Versions/A/Resources/AXVisualSupportAgent.app/Contents/MacOS/AXVisualSupportAgent`

```diff

 		<string>kTCCServiceAccessibility</string>
 		<string>kTCCServiceAccessibilityPerTarget</string>
 		<string>kTCCServicePostEvent</string>
+		<string>kTCCServicePostEventPerTarget</string>
 		<string>kTCCServiceListenEvent</string>
+		<string>kTCCServiceListenEventPerTarget</string>
 	</array>
 	<key>com.apple.rootless.critical</key>
 	<true/>

```
### AXVisualSupportAgent

> `/System/Library/PrivateFrameworks/UniversalAccess.framework/Versions/Current/Resources/AXVisualSupportAgent.app/Contents/MacOS/AXVisualSupportAgent`

```diff

 		<string>kTCCServiceAccessibility</string>
 		<string>kTCCServiceAccessibilityPerTarget</string>
 		<string>kTCCServicePostEvent</string>
+		<string>kTCCServicePostEventPerTarget</string>
 		<string>kTCCServiceListenEvent</string>
+		<string>kTCCServiceListenEventPerTarget</string>
 	</array>
 	<key>com.apple.rootless.critical</key>
 	<true/>

```
### iCloudNotificationAgent

> `/System/Library/PrivateFrameworks/iCloudNotification.framework/iCloudNotificationAgent`

```diff

 	<key>com.apple.security.exception.shared-preference.read-only</key>
 	<array>
 		<string>com.apple.CloudSubscriptionFeatures</string>
+		<string>com.apple.assistant.public</string>
+		<string>com.apple.assistant.backedup</string>
 	</array>
 	<key>com.apple.security.exception.shared-preference.read-write</key>
 	<array>

```


### SystemOS

### com.apple.WebKit.WebContent.CaptivePortal

> `/System/Library/Frameworks/WebKit.framework/Versions/A/XPCServices/com.apple.WebKit.WebContent.CaptivePortal.xpc/Contents/MacOS/com.apple.WebKit.WebContent.CaptivePortal`

```diff

 	<true/>
 	<key>com.apple.developer.web-browser-engine.restrict.notifyd</key>
 	<true/>
+	<key>com.apple.developer.web-browser-engine.webcontent</key>
+	<true/>
 	<key>com.apple.imageio.allowabletypes</key>
 	<array>
 		<string>org.webmproject.webp</string>

```
### com.apple.WebKit.WebContent.Development

> `/System/Library/Frameworks/WebKit.framework/Versions/A/XPCServices/com.apple.WebKit.WebContent.Development.xpc/Contents/MacOS/com.apple.WebKit.WebContent.Development`

```diff

 <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
 <plist version="1.0">
 <dict>
+	<key>com.apple.developer.web-browser-engine.webcontent</key>
+	<true/>
 	<key>com.apple.private.usd.enableusdgltf</key>
 	<true/>
 	<key>com.apple.security.cs.allow-jit</key>

```
### com.apple.WebKit.WebContent.EnhancedSecurity

> `/System/Library/Frameworks/WebKit.framework/Versions/A/XPCServices/com.apple.WebKit.WebContent.EnhancedSecurity.xpc/Contents/MacOS/com.apple.WebKit.WebContent.EnhancedSecurity`

```diff

 	<true/>
 	<key>com.apple.developer.web-browser-engine.restrict.notifyd</key>
 	<true/>
+	<key>com.apple.developer.web-browser-engine.webcontent</key>
+	<true/>
 	<key>com.apple.pac.shared_region_id</key>
 	<string>WebContent</string>
 	<key>com.apple.private.darwin-notification.introspect</key>

```
### com.apple.WebKit.WebContent

> `/System/Library/Frameworks/WebKit.framework/Versions/A/XPCServices/com.apple.WebKit.WebContent.xpc/Contents/MacOS/com.apple.WebKit.WebContent`

```diff

 	<true/>
 	<key>com.apple.developer.web-browser-engine.restrict.notifyd</key>
 	<true/>
+	<key>com.apple.developer.web-browser-engine.webcontent</key>
+	<true/>
 	<key>com.apple.pac.shared_region_id</key>
 	<string>WebContent</string>
 	<key>com.apple.private.darwin-notification.introspect</key>

```
### com.apple.WebKit.WebContent.CaptivePortal

> `/System/Library/Frameworks/WebKit.framework/Versions/Current/XPCServices/com.apple.WebKit.WebContent.CaptivePortal.xpc/Contents/MacOS/com.apple.WebKit.WebContent.CaptivePortal`

```diff

 	<true/>
 	<key>com.apple.developer.web-browser-engine.restrict.notifyd</key>
 	<true/>
+	<key>com.apple.developer.web-browser-engine.webcontent</key>
+	<true/>
 	<key>com.apple.imageio.allowabletypes</key>
 	<array>
 		<string>org.webmproject.webp</string>

```
### com.apple.WebKit.WebContent.Development

> `/System/Library/Frameworks/WebKit.framework/Versions/Current/XPCServices/com.apple.WebKit.WebContent.Development.xpc/Contents/MacOS/com.apple.WebKit.WebContent.Development`

```diff

 <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
 <plist version="1.0">
 <dict>
+	<key>com.apple.developer.web-browser-engine.webcontent</key>
+	<true/>
 	<key>com.apple.private.usd.enableusdgltf</key>
 	<true/>
 	<key>com.apple.security.cs.allow-jit</key>

```
### com.apple.WebKit.WebContent.EnhancedSecurity

> `/System/Library/Frameworks/WebKit.framework/Versions/Current/XPCServices/com.apple.WebKit.WebContent.EnhancedSecurity.xpc/Contents/MacOS/com.apple.WebKit.WebContent.EnhancedSecurity`

```diff

 	<true/>
 	<key>com.apple.developer.web-browser-engine.restrict.notifyd</key>
 	<true/>
+	<key>com.apple.developer.web-browser-engine.webcontent</key>
+	<true/>
 	<key>com.apple.pac.shared_region_id</key>
 	<string>WebContent</string>
 	<key>com.apple.private.darwin-notification.introspect</key>

```
### com.apple.WebKit.WebContent

> `/System/Library/Frameworks/WebKit.framework/Versions/Current/XPCServices/com.apple.WebKit.WebContent.xpc/Contents/MacOS/com.apple.WebKit.WebContent`

```diff

 	<true/>
 	<key>com.apple.developer.web-browser-engine.restrict.notifyd</key>
 	<true/>
+	<key>com.apple.developer.web-browser-engine.webcontent</key>
+	<true/>
 	<key>com.apple.pac.shared_region_id</key>
 	<string>WebContent</string>
 	<key>com.apple.private.darwin-notification.introspect</key>

```


