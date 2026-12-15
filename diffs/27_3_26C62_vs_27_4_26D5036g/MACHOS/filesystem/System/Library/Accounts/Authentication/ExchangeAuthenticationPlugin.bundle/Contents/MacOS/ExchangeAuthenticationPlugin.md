## ExchangeAuthenticationPlugin

> `/System/Library/Accounts/Authentication/ExchangeAuthenticationPlugin.bundle/Contents/MacOS/ExchangeAuthenticationPlugin`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__data`

```diff

-846.300.41.0.0
-  __TEXT.__text: 0x1256c
-  __TEXT.__auth_stubs: 0x350
-  __TEXT.__objc_stubs: 0x2a60
-  __TEXT.__objc_methlist: 0x954
-  __TEXT.__const: 0x148
-  __TEXT.__cstring: 0x7b8
-  __TEXT.__oslogstring: 0x2081
-  __TEXT.__objc_classname: 0x181
-  __TEXT.__objc_methname: 0x32ec
-  __TEXT.__objc_methtype: 0x92f
-  __TEXT.__gcc_except_tab: 0x25c
-  __TEXT.__unwind_info: 0x5c8
-  __DATA_CONST.__const: 0x8a0
-  __DATA_CONST.__cfstring: 0x660
-  __DATA_CONST.__objc_classlist: 0x48
+846.400.21.0.0
+  __TEXT.__text: 0x15510
+  __TEXT.__auth_stubs: 0x390
+  __TEXT.__objc_stubs: 0x2fc0
+  __TEXT.__objc_methlist: 0xa74
+  __TEXT.__const: 0x168
+  __TEXT.__cstring: 0x836
+  __TEXT.__oslogstring: 0x26cc
+  __TEXT.__objc_classname: 0x1cf
+  __TEXT.__objc_methname: 0x3974
+  __TEXT.__objc_methtype: 0x9ee
+  __TEXT.__gcc_except_tab: 0x2a8
+  __TEXT.__unwind_info: 0x688
+  __DATA_CONST.__const: 0xad0
+  __DATA_CONST.__cfstring: 0x6c0
+  __DATA_CONST.__objc_classlist: 0x60
   __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_superrefs: 0x28
+  __DATA_CONST.__objc_superrefs: 0x30
   __DATA_CONST.__objc_arraydata: 0x8
   __DATA_CONST.__objc_arrayobj: 0x18
   __DATA_CONST.__objc_intobj: 0x60
-  __DATA_CONST.__auth_got: 0x1b8
-  __DATA_CONST.__got: 0x3d0
-  __DATA.__objc_const: 0x13b0
-  __DATA.__objc_selrefs: 0xbc0
-  __DATA.__objc_ivar: 0x90
-  __DATA.__objc_data: 0x2d0
+  __DATA_CONST.__auth_got: 0x1d8
+  __DATA_CONST.__got: 0x448
+  __DATA.__objc_const: 0x1628
+  __DATA.__objc_selrefs: 0xd18
+  __DATA.__objc_ivar: 0xa8
+  __DATA.__objc_data: 0x3c0
   __DATA.__data: 0x180
-  __DATA.__bss: 0x10
+  __DATA.__bss: 0x50
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /System/Library/PrivateFrameworks/ExchangeWebServices.framework/Versions/A/ExchangeWebServices
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 381
-  Symbols:   215
-  CStrings:  714
+  Functions: 429
+  Symbols:   246
+  CStrings:  799
 
Symbols:
+ _CFBooleanGetTypeID
+ _CFBooleanGetValue
+ _CFGetTypeID
+ _OBJC_CLASS_$_ACAccount
+ _OBJC_CLASS_$_EWSGraphClassifierResolution
+ _OBJC_CLASS_$_EWSGraphDisallowPolicy
+ _OBJC_CLASS_$_EWSGraphDisallowPreflight
+ _OBJC_CLASS_$_EWSMailboxLocationStore
+ _OBJC_CLASS_$_EWSServerConfigurationFetcher
+ _OBJC_CLASS_$_EWSServerConfigurationStore
+ _OBJC_CLASS_$_NSCharacterSet
+ _OBJC_CLASS_$_NSCountedSet
+ _OBJC_CLASS_$_NSLocale
+ _OBJC_IVAR_$_ExchangeAuthenticationPlugin._internalVerifySaveLock
+ _OBJC_IVAR_$_ExchangeAuthenticationPlugin._internalVerifySaves
+ _OBJC_IVAR_$_ExchangeAuthenticationPlugin._serverConfigurationFetcher
+ _OBJC_METACLASS_$_EWSGraphClassifierResolution
+ _OBJC_METACLASS_$_EWSGraphDisallowPolicy
+ _OBJC_METACLASS_$_EWSGraphDisallowPreflight
+ _kEWSGraphDisallowPreflightDecideTimeout
+ _kEWSGraphDisallowPreflightWarmTimeout
+ _kEWSGraphMigrationRefusalReportOptionKey
+ _kEWSServerConfigurationGraphDisallowedDomainsKey
+ _kEWSServerConfigurationGraphNewEnrollmentPausedKey
+ _kEWSServerConfigurationValidityInterval
+ _kExchangeGraphDisallowPreflightModeDecide
+ _kExchangeGraphDisallowPreflightModeWarm
+ _kExchangeGraphDisallowPreflightOptionKey
+ _kExchangeGraphDisallowedKey
+ _kExchangeGraphMigrationRefusalHoldInterval
+ _kExchangeGraphMigrationRefusalTime
+ _os_log_create
- _OBJC_CLASS_$_EWSRetirementAlertPolicy
CStrings:
+ "*"
+ "*."
+ "."
+ "@\"EWSServerConfigurationFetcher\""
+ "@\"NSCountedSet\""
+ "Dropped the internal verify-save marker for account %{public}@: saveAccount:'s completion never fired within 60s"
+ "EWS refused Graph cutover eligible account %{public}@; dropped its refresh token and prompting for reauthentication."
+ "EWS refused account %{public}@; nothing to do (graphEndpoint=%{public}d disallowed=%{public}d configCached=%{public}d eligible=%{public}d refreshToken=%{public}d lastRefusal=%{public}.0f)."
+ "EWSGraphClassifierResolution"
+ "EWSGraphDisallowPolicy"
+ "EWSGraphDisallowPreflight"
+ "Graph disallow decision: mode=decide reason=%{public}s fetched=%{public}s"
+ "Graph is disallowed for domain %{public}@, account stays on EWS"
+ "Graph new enrollment is paused, account %{public}@ stays on EWS"
+ "GraphDisallow"
+ "Not clearing the refresh token of refused account %{public}@: a prompt is already in flight for it."
+ "Not marking an internal verify save: the account has no identifier, so its verify can still consume the Graph upgrade offer"
+ "Not prompting refused account %{public}@: the refresh token was not cleared (match=%{public}ld saved=%{public}d)."
+ "OAuth account has no refresh token (confirmed by a read with the error kept); requesting reauthentication (shouldAvoidUI=%hhd)."
+ "OAuth renewal: account %{public}@ is no longer in the store, deferring instead of invalidating."
+ "OAuth renewal: no credential lookup key for %{public}@ (ACErrorCredentialNotFound), deferring instead of invalidating."
+ "OAuth renewal: no refresh token confirmed for %{public}@ by a keychain read with the error kept."
+ "OAuth renewal: no refresh token on the passed snapshot, but a fresh read of %{public}@ still has one (stale snapshot), deferring instead of invalidating."
+ "OAuth renewal: the credential read for %{public}@ failed (%{public}@:%ld), deferring instead of invalidating."
+ "V2 classifier exceeded %d s deadline after confirming Exchange Online; failing discovery"
+ "Verify for account %{public}@ comes from this plugin's own save, so not consuming the Graph upgrade offer"
+ "_clearRefreshTokenAndPromptForRefusedAccount:refreshToken:store:completion:"
+ "_clearRejectedRefreshToken:forAccount:store:onCurrentMatch:savedCompletion:"
+ "_confirmedExchangeOnline"
+ "_internalVerifySaveLock"
+ "_internalVerifySaves"
+ "_listEntryMatchingDomain:inList:"
+ "_lowercaseDomain:"
+ "_normalizedDomainForEmailAddress:"
+ "_normalizedListEntry:"
+ "_recordGraphMigrationRefusalForAccount:accountStore:completion:"
+ "_resolved"
+ "_saveAccountWithVerification:store:completion:"
+ "_serverConfigurationFetcher"
+ "_stringByStrippingOneTrailingDot:"
+ "actionForGraphMigrationRefusal:"
+ "an EWS refusal on a Graph-capable build"
+ "autodiscoverV2ForEmail:protocol:retrieveAuthURI:allowGraphClassification:completionHandler:"
+ "cachedConfiguration"
+ "claim"
+ "claimForDeadline"
+ "com.apple.ExchangeWebServices"
+ "confirmExchangeOnline"
+ "credentialForAccount:serviceID:handler:"
+ "disallowReasonForAccount:"
+ "disallowReasonForAccount:store:newEnrollmentPausedBypassed:domainsBypassed:"
+ "disallowReasonForEmailAddress:newEnrollmentPausedValue:domainsValue:newEnrollmentPausedBypassed:domainsBypassed:"
+ "en_US_POSIX"
+ "fetchForcingRefreshWithTimeout:completion:"
+ "graphDisallowedDomainsBypassEnabled"
+ "graphNewEnrollmentPausedBypassEnabled"
+ "hasCachedConfiguration"
+ "hasPrefix:"
+ "hasSuffix:"
+ "initWithAccountType:"
+ "initWithStore:"
+ "isGraphCapableBuild"
+ "localeWithLocaleIdentifier:"
+ "logDisallowReason:forAccount:"
+ "logDisallowReason:forAccount:store:newEnrollmentPausedBypassed:domainsBypassed:"
+ "lowercaseStringWithLocale:"
+ "needsRefreshWithValidityInterval:"
+ "no"
+ "noRefreshTokenDecisionForCredential:error:"
+ "paused"
+ "preferredEmailAddressForAccount:"
+ "prepareStore:fetcher:completion:"
+ "q40@0:8@16@24B32B36"
+ "q40@0:8{?=BBBBBdd}16"
+ "q48@0:8@16@24@32B40B44"
+ "rangeOfString:"
+ "rangeOfString:options:"
+ "refreshIfStaleWithValidityInterval:"
+ "replyForAccount:mode:store:fetcher:newEnrollmentPausedBypassed:domainsBypassed:completion:"
+ "sharedStore"
+ "shouldReportGraphMigrationRefusalWithReason:"
+ "stringByTrimmingCharactersInSet:"
+ "substringFromIndex:"
+ "substringToIndex:"
+ "v12@?0B8"
+ "v16@?0@\"ACAccount\"8"
+ "v24@?0@\"ACAccountCredential\"8@\"NSError\"16"
+ "v32@0:8q16@24"
+ "v48@0:8q16@24@32B40B44"
+ "v56@0:8@16@24@32@?40@?48"
+ "v64@0:8@16@24@32@40B48B52@?56"
+ "whitespaceAndNewlineCharacterSet"
+ "yes"
- "B24@0:8B16B20"
- "OAuth account has no refresh token (confirmed via store re-read); requesting reauthentication (shouldAvoidUI=%hhd)."
- "OAuth renewal: no refresh token on the passed snapshot, but the fresh store read %{public}@ — deferring instead of invalidating."
- "autodiscoverV2ForEmail:protocol:retrieveAuthURI:completionHandler:"
- "freshCredentialConfirmsNoRefreshToken:hasRefreshToken:"
- "locationStore"
- "still has a refresh token (stale snapshot)"
- "was nil (keychain locked?)"
```
