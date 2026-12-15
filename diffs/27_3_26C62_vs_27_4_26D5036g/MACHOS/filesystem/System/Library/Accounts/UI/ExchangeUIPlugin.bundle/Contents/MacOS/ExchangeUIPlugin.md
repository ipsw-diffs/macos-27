## ExchangeUIPlugin

> `/System/Library/Accounts/UI/ExchangeUIPlugin.bundle/Contents/MacOS/ExchangeUIPlugin`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-846.300.41.0.0
-  __TEXT.__text: 0xd470
-  __TEXT.__auth_stubs: 0x3c0
-  __TEXT.__objc_stubs: 0x2820
-  __TEXT.__objc_methlist: 0x894
-  __TEXT.__const: 0xa8
-  __TEXT.__cstring: 0x1b64
-  __TEXT.__objc_methname: 0x2938
+846.400.21.0.0
+  __TEXT.__text: 0x10010
+  __TEXT.__auth_stubs: 0x3d0
+  __TEXT.__objc_stubs: 0x2bc0
+  __TEXT.__objc_methlist: 0x964
+  __TEXT.__const: 0xc8
+  __TEXT.__cstring: 0x2035
+  __TEXT.__objc_methname: 0x2ece
   __TEXT.__objc_classname: 0xd2
-  __TEXT.__objc_methtype: 0x3f9
-  __TEXT.__gcc_except_tab: 0xd0
-  __TEXT.__oslogstring: 0x7ec
+  __TEXT.__objc_methtype: 0x435
+  __TEXT.__gcc_except_tab: 0x164
+  __TEXT.__oslogstring: 0x8ca
   __TEXT.__ustring: 0x9a
-  __TEXT.__unwind_info: 0x3c8
-  __DATA_CONST.__const: 0x668
-  __DATA_CONST.__cfstring: 0xd00
+  __TEXT.__unwind_info: 0x4b0
+  __DATA_CONST.__const: 0x878
+  __DATA_CONST.__cfstring: 0xee0
   __DATA_CONST.__objc_classlist: 0x38
   __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_superrefs: 0x10
   __DATA_CONST.__objc_intobj: 0x48
-  __DATA_CONST.__auth_got: 0x1f0
-  __DATA_CONST.__got: 0x340
-  __DATA.__objc_const: 0xc48
-  __DATA.__objc_selrefs: 0xbc8
-  __DATA.__objc_ivar: 0xa4
+  __DATA_CONST.__auth_got: 0x1f8
+  __DATA_CONST.__got: 0x398
+  __DATA.__objc_const: 0xcf8
+  __DATA.__objc_selrefs: 0xcb0
+  __DATA.__objc_ivar: 0xb8
   __DATA.__objc_data: 0x230
   __DATA.__data: 0xc0
   __DATA.__bss: 0x20

   - /System/Library/PrivateFrameworks/ExchangeWebServices.framework/Versions/A/ExchangeWebServices
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 254
-  Symbols:   200
-  CStrings:  680
+  Functions: 301
+  Symbols:   215
+  CStrings:  743
 
Symbols:
+ _ACAccountPropertyEWSRootFolderID
+ _EOAuthGraphDisallowedFromPreflightReply
+ _EOAuthSendGraphDisallowPreflight
+ _OBJC_CLASS_$_ACAccount
+ _OBJC_CLASS_$_EWSGraphSignInIdentityVerifier
+ _OBJC_CLASS_$_NSBox
+ _OBJC_CLASS_$_NSMutableSet
+ _OBJC_CLASS_$_NSURLQueryItem
+ _SecDistinguishedNameCopyNormalizedSequence
+ _kExchangeGraphDisallowPreflightModeDecide
+ _kExchangeGraphDisallowPreflightModeWarm
+ _kExchangeGraphDisallowPreflightOptionKey
+ _kExchangeGraphDisallowedKey
+ _kExchangeGraphUpgradeOfferPendingKey
+ _kExchangeUIOAuthCutoverDiscoveryBackstop
CStrings:
+ "-[ExchangeOAuthWebLoginViewController _commitCutoverCredentialAfterIdentityCheckWithAccessToken:refreshToken:expiryDate:]_block_invoke"
+ "-[ExchangeOAuthWebLoginViewController _commitGraphReauthCredentialWithAccessToken:refreshToken:expiryDate:idTokenValidator:]_block_invoke"
+ "-[ExchangeOAuthWebLoginViewController _reloadSignInAfterIdentityMismatch]"
+ "-[ExchangeOAuthWebLoginViewController _warnAfterIdentityMismatchInSignIn:signedInAddress:continueHandler:]"
+ "@\"NSBox\""
+ "CONTINUE_ANYWAY"
+ "Cert picker: auto-selecting the single issuer-matched identity"
+ "Cert picker: not auto-selecting (candidates=%lu issuersAdvertised=%lu issuerMatched=%d pickerRejected=%d)"
+ "ERROR_DIFFERENT_ACCOUNT_MESSAGE"
+ "ERROR_DIFFERENT_ACCOUNT_MESSAGE_NO_SIGNED_IN_ADDRESS"
+ "ERROR_DIFFERENT_ACCOUNT_TITLE"
+ "Graph %@ identity mismatch for %@; asking whether to continue"
+ "Graph %{public}@ identity mismatch; user chose to continue"
+ "Graph cutover identity check could not complete for %@ with error %@; continuing without it"
+ "Graph re-auth identity check could not complete for %@ with error %@; continuing without it"
+ "No window to present the sign-in identity-mismatch prompt on; ending the flow without asking"
+ "Restored web view for a second authorize load: intoBox=%d inWindow=%d"
+ "SIGN_IN_AGAIN"
+ "Sign-in retry for %@ is no longer an identity-checked sign-in; ending the flow"
+ "TB,N,V_graphDisallowedForCurrentSetup"
+ "_commitCutoverCredentialAfterIdentityCheckWithAccessToken:refreshToken:expiryDate:"
+ "_commitGraphReauthCredentialWithAccessToken:refreshToken:expiryDate:idTokenValidator:"
+ "_commitValidatedTokensWithAccessToken:refreshToken:expiryDate:grantedScope:idTokenValidator:"
+ "_cutoverGraphDisallowPreflightBackstop"
+ "_cutoverGraphDisallowed"
+ "_endFlowAfterIdentityMismatchDeclined"
+ "_forceAccountSelection"
+ "_graphDisallowedForCurrentSetup"
+ "_identityMismatchAlertForSignedInAddress:inBundle:"
+ "_isGraphScopedSignIn"
+ "_preflightGraphDisallowWithCompletion:"
+ "_presentIdentityMismatchAlert:inWindow:completion:"
+ "_reloadSignInAfterIdentityMismatch"
+ "_sendGraphDisallowPreflightForEmailAddress:completion:"
+ "_sendGraphDisallowPreflightWithMode:emailAddress:completion:"
+ "_signInIsIdentityChecked"
+ "_verifySignInIdentityWithAccessToken:graphHost:completion:"
+ "_warnAfterIdentityMismatchInSignIn:signedInAddress:continueHandler:"
+ "_webViewBoxBeforeRemoval"
+ "_writeGraphReauthCredentialWithAccessToken:refreshToken:expiryDate:idTokenValidator:"
+ "array"
+ "autodiscoverV2ForEmail:protocol:retrieveAuthURI:allowGraphClassification:completionHandler:"
+ "contentView"
+ "cutover"
+ "d16@0:8"
+ "graphDisallowedForCurrentSetup"
+ "isViewLoaded"
+ "localizedStringWithFormat:"
+ "objectID"
+ "prompt"
+ "queryItemWithName:value:"
+ "queryItems"
+ "re-auth"
+ "select_account"
+ "setContentView:"
+ "setGraphDisallowedForCurrentSetup:"
+ "setHasDestructiveAction:"
+ "setQueryItems:"
+ "setURL:"
+ "setWithCapacity:"
+ "v24@?0@\"NSURLRequest\"8@?<v@?@\"NSData\"@\"NSURLResponse\"@\"NSError\">16"
+ "v32@?0q8@\"NSString\"16@\"NSError\"24"
+ "v48@0:8@16@24@32@40"
+ "v56@0:8@16@24@32@40@48"
+ "verifyWithAccessToken:graphHost:expectedEmailAddress:expectedUsername:expectedRootFolderID:transientRetryDelay:performRequest:completion:"
- "autodiscoverV2ForEmail:protocol:retrieveAuthURI:completionHandler:"
- "setWithArray:"
```
