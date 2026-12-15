## ExchangeWebServices

> `/System/Library/PrivateFrameworks/ExchangeWebServices.framework/Versions/A/ExchangeWebServices`

```diff

-846.300.41.0.0
-  __TEXT.__text: 0x43bd8
-  __TEXT.__objc_methlist: 0xb4a8
-  __TEXT.__const: 0x1b0
-  __TEXT.__cstring: 0xacf7
-  __TEXT.__oslogstring: 0x1420
-  __TEXT.__gcc_except_tab: 0x5f0
-  __TEXT.__unwind_info: 0x1890
+846.400.21.0.0
+  __TEXT.__text: 0x476cc
+  __TEXT.__objc_methlist: 0xb6e0
+  __TEXT.__const: 0x1d4
+  __TEXT.__cstring: 0xb057
+  __TEXT.__oslogstring: 0x1643
+  __TEXT.__gcc_except_tab: 0x658
+  __TEXT.__unwind_info: 0x1970
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x2668
-  __DATA_CONST.__objc_classlist: 0xfb8
+  __DATA_CONST.__const: 0x26c8
+  __DATA_CONST.__objc_classlist: 0xfd0
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x70
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4168
+  __DATA_CONST.__objc_selrefs: 0x4320
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x458
-  __DATA_CONST.__objc_arraydata: 0x110
-  __DATA_CONST.__got: 0x1108
-  __AUTH_CONST.__const: 0x7d0
-  __AUTH_CONST.__cfstring: 0x10d60
-  __AUTH_CONST.__objc_const: 0x4a568
-  __AUTH_CONST.__objc_arrayobj: 0x90
+  __DATA_CONST.__objc_arraydata: 0x98
+  __DATA_CONST.__got: 0x1118
+  __AUTH_CONST.__const: 0x960
+  __AUTH_CONST.__cfstring: 0x11000
+  __AUTH_CONST.__objc_const: 0x4a890
   __AUTH_CONST.__objc_intobj: 0x90
-  __AUTH_CONST.__auth_got: 0x340
-  __AUTH.__objc_data: 0x9d30
-  __DATA.__objc_ivar: 0x103c
+  __AUTH_CONST.__objc_arrayobj: 0x78
+  __AUTH_CONST.__auth_got: 0x370
+  __AUTH.__objc_data: 0x9e20
+  __DATA.__objc_ivar: 0x1060
   __DATA.__data: 0x550
-  __DATA.__bss: 0x2a0
+  __DATA.__bss: 0x2c0
   __DATA.__common: 0x8
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/CFNetwork.framework/Versions/A/CFNetwork

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libicucore.A.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 3349
-  Symbols:   9277
-  CStrings:  2296
+  Functions: 3419
+  Symbols:   9444
+  CStrings:  2347
 
Symbols:
+ +[EWSAccountIdentityPolicy displayAddressForObservedPrincipalName:observedMail:]
+ +[EWSAccountIdentityPolicy mailboxGUIDFromExchangeID:]
+ +[EWSAccountIdentityPolicy matchForExpectedEmailAddress:expectedUsername:observedPrincipalName:observedMail:observedProxyAddresses:]
+ +[EWSAccountIdentityPolicy matchForExpectedMailboxID:observedMailboxID:]
+ +[EWSExchangeServiceBindingTask _webServicesErrorForParseError:]
+ +[EWSGraphSignInIdentityVerifier _GETRequestWithHost:path:select:accessToken:]
+ +[EWSGraphSignInIdentityVerifier _checkMailboxWithAccessToken:graphHost:addressVerdict:meStatus:expectedRootFolderID:signedInAddress:performRequest:completion:]
+ +[EWSGraphSignInIdentityVerifier _finishWithVerdict:decidedBy:meStatus:inboxStatus:expectedRootFolderID:observedMailboxID:signedInAddress:requestError:completion:]
+ +[EWSGraphSignInIdentityVerifier _perform:with:completion:]
+ +[EWSGraphSignInIdentityVerifier _requestUserWithAccessToken:graphHost:select:retryWithoutProxies:expectedEmailAddress:expectedUsername:expectedRootFolderID:performRequest:completion:]
+ +[EWSGraphSignInIdentityVerifier verifyWithAccessToken:graphHost:expectedEmailAddress:expectedUsername:expectedRootFolderID:transientRetryDelay:performRequest:completion:]
+ +[EWSMailboxDenialPolicy shouldReportGraphMigrationRefusalWithReason:]
+ +[EWSMailboxLocationPolicy intervalSinceDate:]
+ +[EWSMailboxLocationPolicy retryIsDueAfterInterval:retryInterval:]
+ +[EWSMailboxLocationPolicy shouldRecordClassificationAttemptForStatusCode:]
+ +[EWSMailboxLocationStore sharedStore]
+ +[ExchangeOAuthClient graphDisallowedDomainsBypassEnabled]
+ +[ExchangeOAuthClient graphNewEnrollmentPausedBypassEnabled]
+ +[ExchangeOAuthClient isGraphCapableBuildWithGraphSyncEnabled:graphMigrationEnabled:]
+ +[ExchangeOAuthClient isGraphCapableBuild]
+ -[EWSAutodiscoverV2Binding sendMessage:withProtocol:retrieveAuthURI:allowGraphClassification:]
+ -[EWSAutodiscoverV2Operation allowGraphClassification]
+ -[EWSAutodiscoverV2Operation initWithEmailAddress:binding:boundsProbeLifetime:allowGraphClassification:]
+ -[EWSExchangeServiceBinding _accountEligibleForGraphMigrationReporting]
+ -[EWSExchangeServiceBinding _cancelTaskIfParserRejectedResponse:response:]
+ -[EWSExchangeServiceBinding _reportGraphMigrationRefusalWithReason:]
+ -[EWSExchangeServiceBinding _unfreezeDate]
+ -[EWSExchangeServiceBindingTask _waitForCompletionWithLock:deadline:ceiling:]
+ -[EWSExchangeServiceBindingTask backOffAllowance]
+ -[EWSExchangeServiceBindingTask claimParserRejection]
+ -[EWSExchangeServiceBindingTask errorByReplacingRejectionCancellation:]
+ -[EWSExchangeServiceBindingTask onWireSince]
+ -[EWSExchangeServiceBindingTask parserRejectedResponse]
+ -[EWSExchangeServiceBindingTask prepareForNextAttempt]
+ -[EWSExchangeServiceBindingTask setBackOffAllowance:]
+ -[EWSExchangeServiceBindingTask setOnWireSince:]
+ -[EWSExchangeServiceBindingTask setParserRejectedResponse:]
+ -[EWSMailboxDenialStore clearAllDenials]
+ -[EWSMailboxLocationStore clearAllAttemptDates]
+ -[EWSRetirementAlertCoordinator _discardAllRetiredState]
+ -[EWSRetirementAlertCoordinator _retiredForGraphCapableBuild]
+ -[EWSRetirementAlertCoordinator graphCapableBuildProvider]
+ -[EWSRetirementAlertCoordinator setGraphCapableBuildProvider:]
+ -[EWSRetirementAlertStore discardAllAlertHistory]
+ -[EWSServerConfigurationFetcher _fetchURL:allowingExpensiveAndConstrainedNetworks:resourceTimeout:completion:]
+ -[EWSServerConfigurationFetcher _storeData:response:error:]
+ -[EWSServerConfigurationFetcher fetchForcingRefreshWithTimeout:completion:]
+ -[EWSServerConfigurationStore cachedConfiguration]
+ -[EWSServerConfigurationStore hasCachedConfiguration]
+ -[ExchangeAutodiscovererV2 autodiscoverV2ForEmail:protocol:retrieveAuthURI:allowGraphClassification:completionHandler:]
+ -[SOAPParser _rejectResponseForReason:]
+ -[SOAPParser parser:foundExternalEntityDeclarationWithName:publicID:systemID:]
+ -[SOAPParser parser:foundInternalEntityDeclarationWithName:value:]
+ -[_SOAPByteScreen screenChunk:]
+ GCC_except_table16
+ GCC_except_table34
+ GCC_except_table38
+ GCC_except_table45
+ GCC_except_table46
+ GCC_except_table54
+ GCC_except_table57
+ GCC_except_table59
+ GCC_except_table65
+ GCC_except_table66
+ GCC_except_table67
+ _EIDNormalizedAddress
+ _EWSGraphSignInIdentityLog.log
+ _EWSGraphSignInIdentityLog.onceToken
+ _OBJC_CLASS_$_EWSAccountIdentityPolicy
+ _OBJC_CLASS_$_EWSGraphSignInIdentityVerifier
+ _OBJC_CLASS_$__SOAPByteScreen
+ _OBJC_IVAR_$_EWSAutodiscoverV2Operation._allowGraphClassification
+ _OBJC_IVAR_$_EWSExchangeServiceBinding._frozenBindingTasks
+ _OBJC_IVAR_$_EWSExchangeServiceBindingTask._backOffAllowance
+ _OBJC_IVAR_$_EWSExchangeServiceBindingTask._onWireSince
+ _OBJC_IVAR_$_EWSExchangeServiceBindingTask._parserRejectedResponse
+ _OBJC_IVAR_$_EWSRetirementAlertCoordinator._graphCapableBuildProvider
+ _OBJC_IVAR_$_SOAPParser._byteScreen
+ _OBJC_IVAR_$__SOAPByteScreen._tail
+ _OBJC_IVAR_$__SOAPByteScreen._tailLength
+ _OBJC_METACLASS_$_EWSAccountIdentityPolicy
+ _OBJC_METACLASS_$_EWSGraphSignInIdentityVerifier
+ _OBJC_METACLASS_$__SOAPByteScreen
+ _SOAPUnsafeReason
+ _SOAPUnsafeReason.ebcdicXMLDeclaration
+ __OBJC_$_CLASS_METHODS_EWSAccountIdentityPolicy
+ __OBJC_$_CLASS_METHODS_EWSGraphSignInIdentityVerifier
+ __OBJC_$_INSTANCE_METHODS__SOAPByteScreen
+ __OBJC_$_INSTANCE_VARIABLES__SOAPByteScreen
+ __OBJC_CLASS_RO_$_EWSAccountIdentityPolicy
+ __OBJC_CLASS_RO_$_EWSGraphSignInIdentityVerifier
+ __OBJC_CLASS_RO_$__SOAPByteScreen
+ __OBJC_METACLASS_RO_$_EWSAccountIdentityPolicy
+ __OBJC_METACLASS_RO_$_EWSGraphSignInIdentityVerifier
+ __OBJC_METACLASS_RO_$__SOAPByteScreen
+ ___110-[EWSServerConfigurationFetcher _fetchURL:allowingExpensiveAndConstrainedNetworks:resourceTimeout:completion:]_block_invoke
+ ___160+[EWSGraphSignInIdentityVerifier _checkMailboxWithAccessToken:graphHost:addressVerdict:meStatus:expectedRootFolderID:signedInAddress:performRequest:completion:]_block_invoke
+ ___171+[EWSGraphSignInIdentityVerifier verifyWithAccessToken:graphHost:expectedEmailAddress:expectedUsername:expectedRootFolderID:transientRetryDelay:performRequest:completion:]_block_invoke
+ ___171+[EWSGraphSignInIdentityVerifier verifyWithAccessToken:graphHost:expectedEmailAddress:expectedUsername:expectedRootFolderID:transientRetryDelay:performRequest:completion:]_block_invoke_2
+ ___171+[EWSGraphSignInIdentityVerifier verifyWithAccessToken:graphHost:expectedEmailAddress:expectedUsername:expectedRootFolderID:transientRetryDelay:performRequest:completion:]_block_invoke_3
+ ___184+[EWSGraphSignInIdentityVerifier _requestUserWithAccessToken:graphHost:select:retryWithoutProxies:expectedEmailAddress:expectedUsername:expectedRootFolderID:performRequest:completion:]_block_invoke
+ ___38+[EWSMailboxLocationStore sharedStore]_block_invoke
+ ___50+[EWSRetirementAlertCoordinator sharedCoordinator]_block_invoke_4
+ ___59+[EWSGraphSignInIdentityVerifier _perform:with:completion:]_block_invoke
+ ___75-[EWSServerConfigurationFetcher fetchForcingRefreshWithTimeout:completion:]_block_invoke
+ ___EWSGraphSignInIdentityLog_block_invoke
+ ___block_descriptor_32_e5_B8?0l
+ ___block_descriptor_40_e8_32bs_e46_v32?0"NSData"8"NSURLResponse"16"NSError"24l
+ ___block_descriptor_40_e8_32w_e46_v32?0"NSData"8"NSURLResponse"16"NSError"24l
+ ___block_descriptor_48_e8_32bs_e66_v24?0"NSURLRequest"8?<v?"NSData""NSURLResponse""NSError">16l
+ ___block_descriptor_56_e8_32s40bs48bs_e5_v8?0l
+ ___block_descriptor_56_e8_32s40bs48r_e46_v32?0"NSData"8"NSURLResponse"16"NSError"24l
+ ___block_descriptor_64_e8_32s40bs48bs_e46_v32?0"NSData"8"NSURLResponse"16"NSError"24l
+ ___block_descriptor_80_e8_32s40s48bs_e37_v32?0"NSDictionary"8q16"NSError"24l
+ ___block_descriptor_97_e8_32s40s48s56s64s72bs80bs_e37_v32?0"NSDictionary"8q16"NSError"24l
+ ___copy_helper_block_e8_32s40b48b
+ ___copy_helper_block_e8_32s40b48r
+ ___copy_helper_block_e8_32s40s48b
+ ___copy_helper_block_e8_32s40s48s56s64s72b80b
+ ___copy_helper_block_e8_32w
+ ___destroy_helper_block_e8_32s40s48r
+ ___destroy_helper_block_e8_32s40s48s56s64s72s80s
+ ___destroy_helper_block_e8_32w
+ ___memcpy_chk
+ _kEWSGraphMigrationRefusalReportOptionKey
+ _kEWSServerConfigurationGraphDisallowedDomainsKey
+ _kEWSServerConfigurationGraphNewEnrollmentPausedKey
+ _kExchangeGraphDisallowPreflightModeDecide
+ _kExchangeGraphDisallowPreflightModeWarm
+ _kExchangeGraphDisallowPreflightOptionKey
+ _kExchangeGraphDisallowedKey
+ _kExchangeGraphMigrationRefusalTime
+ _memchr
+ _memcpy
+ _memmem
+ _memmove
+ _objc_msgSend$_GETRequestWithHost:path:select:accessToken:
+ _objc_msgSend$_accountEligibleForGraphMigrationReporting
+ _objc_msgSend$_cancelTaskIfParserRejectedResponse:response:
+ _objc_msgSend$_checkMailboxWithAccessToken:graphHost:addressVerdict:meStatus:expectedRootFolderID:signedInAddress:performRequest:completion:
+ _objc_msgSend$_discardAllRetiredState
+ _objc_msgSend$_fetchURL:allowingExpensiveAndConstrainedNetworks:resourceTimeout:completion:
+ _objc_msgSend$_finishWithVerdict:decidedBy:meStatus:inboxStatus:expectedRootFolderID:observedMailboxID:signedInAddress:requestError:completion:
+ _objc_msgSend$_perform:with:completion:
+ _objc_msgSend$_rejectResponseForReason:
+ _objc_msgSend$_reportGraphMigrationRefusalWithReason:
+ _objc_msgSend$_requestUserWithAccessToken:graphHost:select:retryWithoutProxies:expectedEmailAddress:expectedUsername:expectedRootFolderID:performRequest:completion:
+ _objc_msgSend$_retiredForGraphCapableBuild
+ _objc_msgSend$_storeData:response:error:
+ _objc_msgSend$_unfreezeDate
+ _objc_msgSend$_waitForCompletionWithLock:deadline:ceiling:
+ _objc_msgSend$_webServicesErrorForParseError:
+ _objc_msgSend$abortParsing
+ _objc_msgSend$allowGraphClassification
+ _objc_msgSend$backOffAllowance
+ _objc_msgSend$bytes
+ _objc_msgSend$claimParserRejection
+ _objc_msgSend$clearAllAttemptDates
+ _objc_msgSend$clearAllDenials
+ _objc_msgSend$compare:options:range:
+ _objc_msgSend$containsString:
+ _objc_msgSend$dateByAddingTimeInterval:
+ _objc_msgSend$discardAllAlertHistory
+ _objc_msgSend$displayAddressForObservedPrincipalName:observedMail:
+ _objc_msgSend$earlierDate:
+ _objc_msgSend$errorByReplacingRejectionCancellation:
+ _objc_msgSend$graphCapableBuildProvider
+ _objc_msgSend$hostFQDNFromURL:
+ _objc_msgSend$initWithEmailAddress:binding:boundsProbeLifetime:allowGraphClassification:
+ _objc_msgSend$isGraphCapableBuild
+ _objc_msgSend$isGraphCapableBuildWithGraphSyncEnabled:graphMigrationEnabled:
+ _objc_msgSend$mailboxDenialReason
+ _objc_msgSend$mailboxGUIDFromExchangeID:
+ _objc_msgSend$matchForExpectedEmailAddress:expectedUsername:observedPrincipalName:observedMail:observedProxyAddresses:
+ _objc_msgSend$matchForExpectedMailboxID:observedMailboxID:
+ _objc_msgSend$onWireSince
+ _objc_msgSend$parserRejectedResponse
+ _objc_msgSend$precomposedStringWithCanonicalMapping
+ _objc_msgSend$prepareForNextAttempt
+ _objc_msgSend$queryItemWithName:value:
+ _objc_msgSend$removeObjectIdenticalTo:
+ _objc_msgSend$screenChunk:
+ _objc_msgSend$sendMessage:withProtocol:retrieveAuthURI:allowGraphClassification:
+ _objc_msgSend$setGraphCapableBuildProvider:
+ _objc_msgSend$setOnWireSince:
+ _objc_msgSend$setParserRejectedResponse:
+ _objc_msgSend$setTimeoutInterval:
+ _objc_msgSend$shouldReportGraphMigrationRefusalWithReason:
+ _objc_msgSend$stringWithCapacity:
+ _strncasecmp
- +[EWSRetirementAlertPolicy intervalSinceDate:]
- +[EWSRetirementAlertPolicy retryIsDueAfterInterval:retryInterval:]
- +[EWSRetirementAlertPolicy shouldRecordClassificationAttemptForStatusCode:]
- -[EWSAutodiscoverV2Binding sendMessage:withProtocol:retrieveAuthURI:]
- -[EWSAutodiscoverV2Operation initWithEmailAddress:binding:boundsProbeLifetime:]
- -[EWSServerConfigurationStore clearConfiguration]
- -[ExchangeAutodiscovererV2 autodiscoverV2ForEmail:protocol:retrieveAuthURI:completionHandler:]
- GCC_except_table33
- GCC_except_table36
- GCC_except_table4
- GCC_except_table42
- GCC_except_table43
- GCC_except_table49
- GCC_except_table50
- GCC_except_table51
- GCC_except_table61
- GCC_except_table62
- GCC_except_table63
- ___block_descriptor_48_e8_32s40w_e46_v32?0"NSData"8"NSURLResponse"16"NSError"24l
- ___copy_helper_block_e8_32s40w
- ___destroy_helper_block_e8_32s40w
- _objc_msgSend$initWithEmailAddress:binding:boundsProbeLifetime:
- _objc_msgSend$sendMessage:withProtocol:retrieveAuthURI:
CStrings:
+ "\")"
+ "#EXT#"
+ "#ext#"
+ "$select"
+ "%c"
+ "%{public}@ cancelling %{public}@: the parser rejected a response with status %ld"
+ "%{public}@ mailbox refused with reason %ld on a Graph-capable build; reporting it to the daemon."
+ "%{public}@ parked for server back-off; extending deadline to %{public}@ (request: %{public}@)."
+ "<!ENTITY"
+ "<?xml"
+ "?>"
+ "B8@?0"
+ "EBCDIC signature"
+ "EWSGraphMigrationRefusalReport"
+ "ExchangeGraphDisallowPreflight"
+ "ExchangeGraphDisallowed"
+ "ExchangeGraphMigrationRefusalTime"
+ "ExchangeWebServices"
+ "Graph sign-in identity check: verdict=%{public}s decidedBy=%{public}s meStatus=%ld inboxStatus=%ld decodedExpected=%d decodedObserved=%d"
+ "GraphDisallowedDomains"
+ "GraphNewEnrollmentPaused"
+ "NUL byte"
+ "SOAPParser rejected a response: %{public}s"
+ "SignInIdentity"
+ "This build uses Graph, so the EWS shutoff alert history and recorded refusals were discarded."
+ "address"
+ "allow"
+ "com.apple.exchangewebservices.serverconfig.forcedfetch"
+ "decide"
+ "encoding"
+ "entity declaration"
+ "external entity declaration reported by NSXMLParser"
+ "graphDisallowedDomainsBypass"
+ "graphNewEnrollmentPausedBypass"
+ "id"
+ "internal entity declaration reported by NSXMLParser"
+ "mail"
+ "mailbox"
+ "mismatch"
+ "non-UTF-8 or overlong XML declaration"
+ "proxyAddresses"
+ "requestFailed"
+ "smtp:"
+ "userPrincipalName"
+ "userPrincipalName,mail"
+ "userPrincipalName,mail,proxyAddresses"
+ "utf-8"
+ "utf8"
+ "v1.0/me"
+ "v1.0/me/mailFolders/inbox"
+ "v24@?0@\"NSURLRequest\"8@?<v@?@\"NSData\"@\"NSURLResponse\"@\"NSError\">16"
+ "v32@?0@\"NSDictionary\"8q16@\"NSError\"24"
+ "warm"
+ "\xf0A"
- "\"("
- "graphMigration"
- "\xf01"
```
