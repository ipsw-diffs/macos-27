## libIPTelephony.dylib

> `/System/Library/PrivateFrameworks/IPTelephony.framework/Support/libIPTelephony.dylib`

```diff

-2777.1.0.0.0
-  __TEXT.__text: 0x435c64
+2779.0.0.0.0
+  __TEXT.__text: 0x42eb28
   __TEXT.__init_offsets: 0x18c
   __TEXT.__objc_methlist: 0xf9c
-  __TEXT.__const: 0x1c160
-  __TEXT.__gcc_except_tab: 0x3c004
-  __TEXT.__cstring: 0x129ea
-  __TEXT.__oslogstring: 0x45a67
-  __TEXT.__unwind_info: 0x173f8
+  __TEXT.__const: 0x1be90
+  __TEXT.__gcc_except_tab: 0x3b918
+  __TEXT.__cstring: 0x12844
+  __TEXT.__oslogstring: 0x44e1b
+  __TEXT.__unwind_info: 0x171d8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_selrefs: 0xa38
   __DATA_CONST.__objc_superrefs: 0x70
   __DATA_CONST.__got: 0x378
-  __AUTH_CONST.__const: 0x30078
+  __AUTH_CONST.__const: 0x2fd30
   __AUTH_CONST.__cfstring: 0x2d60
   __AUTH_CONST.__objc_const: 0x1e28
   __AUTH_CONST.__weak_auth_got: 0x28

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libxml2.2.dylib
-  Functions: 14721
-  Symbols:   22641
-  CStrings:  7782
+  Functions: 14638
+  Symbols:   22525
+  CStrings:  7730
 
Symbols:
+ __ZN13SipAuthClient28handleUnauthorizedPushParamsEN3xpc4dictENSt3__18weak_ptrI22SipAuthChallengeSourceEE
+ __ZN21SipRegistrationClient19continueSendRequestERKNSt3__112basic_stringIcNS0_11char_traitsIcEENS0_9allocatorIcEEEEj
+ ___block_descriptor_65_ea8_32s40s48s56r_e22_v16?0"NSDictionary"8l
- __Z15base64UrlDecodeRKNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEPNS_6vectorIhNS3_IhEEEE
- __ZN12SipUserAgent20initializeAuthClientEb
- __ZN12_GLOBAL__N_130RCSPATRequestResponseEventImplD0Ev
- __ZN12_GLOBAL__N_130RCSPATRequestResponseEventImplD1Ev
- __ZN14SipAuthPatInfo11setResponseERKNSt3__110shared_ptrI15SipAuthResponseEE
- __ZN14SipAuthPatInfo16setAuthchallengeENSt3__110shared_ptrI16SipAuthChallengeEE
- __ZN14SipAuthPatInfo23sendChallengeToDelegateEv
- __ZN14SipAuthPatInfo25addAuthorizationToRequestENSt3__110shared_ptrI10SipRequestEE
- __ZN14SipAuthPatInfoD0Ev
- __ZN14SipAuthPatInfoD1Ev
- __ZN14SipAuthPatInfoD2Ev
- __ZN15AnalyticsLogger27logLazuliPATRequestResponseERKN3ims9analytics25RCSPATRequestResponseInfoE
- __ZN16SipAuthPatClient10initializeEv
- __ZN16SipAuthPatClient15setAuthResponseERKNSt3__110shared_ptrI15SipAuthResponseEE
- __ZN16SipAuthPatClient25addAuthorizationToRequestENSt3__110shared_ptrI10SipRequestEEb
- __ZN16SipAuthPatClient25requestSignedDigestOpaqueEPKhmRKNSt3__112basic_stringIcNS2_11char_traitsIcEENS2_9allocatorIcEEEENS2_10shared_ptrI8SipStackEE
- __ZN16SipAuthPatClient26handleAuthChallengeTimeoutENSt3__110shared_ptrI20SipAuthInfoInterfaceEE
- __ZN16SipAuthPatClient26handleUnauthorizedResponseENSt3__110shared_ptrIK11SipResponseEENS0_8weak_ptrI22SipAuthChallengeSourceEE
- __ZN16SipAuthPatClient27requestAthmSpamTokenRequestEv
- __ZN16SipAuthPatClient28handleUnauthorizedPushParamsEN3xpc4dictENSt3__18weak_ptrI22SipAuthChallengeSourceEE
- __ZN16SipAuthPatClient29requestPatAndReputationTokensERKNSt3__16vectorIhNS0_9allocatorIhEEEERKNS0_8optionalIS5_EES6_
- __ZN16SipAuthPatClient30startAuthenticatedRegistrationEv
- __ZN16SipAuthPatClient5clearEv
- __ZN16SipAuthPatClientC2ENSt3__18weak_ptrI8SipStackEENS0_12basic_stringIcNS0_11char_traitsIcEENS0_9allocatorIcEEEE
- __ZN16SipAuthPatClientD0Ev
- __ZN16SipAuthPatClientD1Ev
- __ZN16SipAuthPatClientD2Ev
- __ZN17IMSSIPEventLogger27logLazuliPATRequestResponseERKN3ims9analytics25RCSPATRequestResponseInfoE
- __ZN21ExtensionDeserializer11deserializeERNSt3__16vectorINS_4ItemENS0_9allocatorIS2_EEEE
- __ZN21ExtensionDeserializer4initERKNSt3__112basic_stringIcNS0_11char_traitsIcEENS0_9allocatorIcEEEE
- __ZN21ExtensionDeserializer6createERKNSt3__112basic_stringIcNS0_11char_traitsIcEENS0_9allocatorIcEEEE
- __ZN21SipRegistrationClient19continueSendRequestERKNSt3__112basic_stringIcNS0_11char_traitsIcEENS0_9allocatorIcEEEEjb
- __ZN22SipAuthClientInterface28handleUnauthorizedPushParamsEN3xpc4dictENSt3__18weak_ptrI22SipAuthChallengeSourceEE
- __ZN3ims9analytics26RCSPATRequestResponseEvent6createERKNS0_25RCSPATRequestResponseInfoE
- __ZN3xpc4dictC2ERKS0_
- __ZN3xpc4dictaSERKS0_
- __ZNK11SipResponse20headerWithAuthSchemeERKNSt3__112basic_stringIcNS0_11char_traitsIcEENS0_9allocatorIcEEEE
- __ZNK12_GLOBAL__N_130RCSPATRequestResponseEventImpl7getDictEv
- __ZNK12_GLOBAL__N_130RCSPATRequestResponseEventImpl7getNameEv
- __ZNK14SipAuthPatInfo11isProxyAuthEv
- __ZNK14SipAuthPatInfo19hasAuthSyncResponseEv
- __ZNK14SipAuthPatInfo25createAuthorizationHeaderEv
- __ZNK14SipAuthPatInfo6sourceEv
- __ZNK14SipAuthPatInfo8responseEv
- __ZNK16SipAuthPatClient15currentAuthInfoEv
- __ZNK21SipMessageEncodingMap12createHeaderI24SipWWWAuthenticateHeaderEEPT_v
- __ZNK25SipPrivateTokenAuthScheme10extensionsEv
- __ZNK25SipPrivateTokenAuthScheme12patChallengeEv
- __ZNK25SipPrivateTokenAuthScheme6patKeyEv
- __ZNKSt3__110__function6__funcIZN21SipRegistrationClient19continueSendRequestERKNS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEjbE3$_0FvRS8_EE11target_typeEv
- __ZNKSt3__110__function6__funcIZN21SipRegistrationClient19continueSendRequestERKNS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEjbE3$_0FvRS8_EE6targetERKSt9type_info
- __ZNKSt3__110__function6__funcIZN21SipRegistrationClient19continueSendRequestERKNS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEjbE3$_0FvRS8_EE7__cloneEPNS0_6__baseISD_EE
- __ZNKSt3__110__function6__funcIZN21SipRegistrationClient19continueSendRequestERKNS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEjbE3$_0FvRS8_EE7__cloneEv
- __ZNSt3__110__function6__funcIZN21SipRegistrationClient19continueSendRequestERKNS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEjbE3$_0FvRS8_EE18destroy_deallocateEv
- __ZNSt3__110__function6__funcIZN21SipRegistrationClient19continueSendRequestERKNS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEjbE3$_0FvRS8_EE7destroyEv
- __ZNSt3__110__function6__funcIZN21SipRegistrationClient19continueSendRequestERKNS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEjbE3$_0FvRS8_EEC1B9nqe220106ERKSB_
- __ZNSt3__110__function6__funcIZN21SipRegistrationClient19continueSendRequestERKNS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEjbE3$_0FvRS8_EED0Ev
- __ZNSt3__110__function6__funcIZN21SipRegistrationClient19continueSendRequestERKNS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEjbE3$_0FvRS8_EED1Ev
- __ZNSt3__110__function6__funcIZN21SipRegistrationClient19continueSendRequestERKNS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEjbE3$_0FvRS8_EEclESC_
- __ZNSt3__110shared_ptrI22SipAuthClientInterfaceEC2B9nqe220106IS1_Li0EEERKNS_8weak_ptrIT_EE
- __ZNSt3__112construct_atB9nqe220106I28SipSignedDigestAuthChallengeJRNS_10shared_ptrI25SipSignedDigestAuthSchemeEEEPS1_EEPT_S8_DpOT0_
- __ZNSt3__115allocate_sharedB9nqe220106I21SipDigestAuthResponseNS_9allocatorIS1_EEJELi0EEENS_10shared_ptrIT_EERKT0_DpOT1_
- __ZNSt3__119__allocate_at_leastB9nqe220106INS_9allocatorIP24SipWWWAuthenticateHeaderEENS_16allocator_traitsIS4_EEEENS_19__allocation_resultINT0_7pointerENS8_9size_typeEEERT_m
- __ZNSt3__120__shared_ptr_emplaceI14SipAuthPatInfoNS_9allocatorIS1_EEE16__on_zero_sharedEv
- __ZNSt3__120__shared_ptr_emplaceI14SipAuthPatInfoNS_9allocatorIS1_EEE21__on_zero_shared_weakEv
- __ZNSt3__120__shared_ptr_emplaceI14SipAuthPatInfoNS_9allocatorIS1_EEED0Ev
- __ZNSt3__120__shared_ptr_emplaceI14SipAuthPatInfoNS_9allocatorIS1_EEED1Ev
- __ZNSt3__120__shared_ptr_emplaceI16SipAuthPatClientNS_9allocatorIS1_EEE16__on_zero_sharedEv
- __ZNSt3__120__shared_ptr_emplaceI16SipAuthPatClientNS_9allocatorIS1_EEE21__on_zero_shared_weakEv
- __ZNSt3__120__shared_ptr_emplaceI16SipAuthPatClientNS_9allocatorIS1_EEED0Ev
- __ZNSt3__120__shared_ptr_emplaceI16SipAuthPatClientNS_9allocatorIS1_EEED1Ev
- __ZNSt3__120__shared_ptr_emplaceI21ExtensionDeserializerNS_9allocatorIS1_EEE16__on_zero_sharedEv
- __ZNSt3__120__shared_ptr_emplaceI21ExtensionDeserializerNS_9allocatorIS1_EEE21__on_zero_shared_weakEv
- __ZNSt3__120__shared_ptr_emplaceI21ExtensionDeserializerNS_9allocatorIS1_EEED0Ev
- __ZNSt3__120__shared_ptr_emplaceI21ExtensionDeserializerNS_9allocatorIS1_EEED1Ev
- __ZNSt3__120__shared_ptr_emplaceI21SipDigestAuthResponseNS_9allocatorIS1_EEEC2B9nqe220106IJES3_Li0EEES3_DpOT_
- __ZNSt3__120__shared_ptr_emplaceI25SipSignedDigestAuthSchemeNS_9allocatorIS1_EEEC2B9nqe220106IJR27SipStandardDigestAuthSchemeES3_Li0EEES3_DpOT_
- __ZNSt3__120__shared_ptr_emplaceI28SipSignedDigestAuthChallengeNS_9allocatorIS1_EEEC2B9nqe220106IJRNS_10shared_ptrI25SipSignedDigestAuthSchemeEEES3_Li0EEES3_DpOT_
- __ZNSt3__120__shared_ptr_emplaceIN12_GLOBAL__N_130RCSPATRequestResponseEventImplENS_9allocatorIS2_EEE16__on_zero_sharedEv
- __ZNSt3__120__shared_ptr_emplaceIN12_GLOBAL__N_130RCSPATRequestResponseEventImplENS_9allocatorIS2_EEE21__on_zero_shared_weakEv
- __ZNSt3__120__shared_ptr_emplaceIN12_GLOBAL__N_130RCSPATRequestResponseEventImplENS_9allocatorIS2_EEED0Ev
- __ZNSt3__120__shared_ptr_emplaceIN12_GLOBAL__N_130RCSPATRequestResponseEventImplENS_9allocatorIS2_EEED1Ev
- __ZNSt3__124uniform_int_distributionIjEclINS_26linear_congruential_engineIjLj48271ELj0ELj2147483647EEEEEjRT_RKNS1_10param_typeE
- __ZNSt3__16vectorIN21ExtensionDeserializer4ItemENS_9allocatorIS2_EEE16__destroy_vectorclB9nqe220106Ev
- __ZNSt3__16vectorIN21ExtensionDeserializer4ItemENS_9allocatorIS2_EEE20__throw_length_errorB9nqe220106Ev
- __ZNSt3__16vectorIP24SipWWWAuthenticateHeaderNS_9allocatorIS2_EEE20__throw_length_errorB9nqe220106Ev
- __ZNSt3__16vectorIP24SipWWWAuthenticateHeaderNS_9allocatorIS2_EEE24__emplace_back_slow_pathIJS2_EEEPS2_DpOT_
- __ZNSt3__18functionIFvRNS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEEEC1IZN21SipRegistrationClient19continueSendRequestERKS6_jbE3$_0vEET_
- __ZTI14SipAuthPatInfo
- __ZTI16SipAuthPatClient
- __ZTIN12_GLOBAL__N_130RCSPATRequestResponseEventImplE
- __ZTIN3ims9analytics26RCSPATRequestResponseEventE
- __ZTINSt3__110__function6__funcIZN21SipRegistrationClient19continueSendRequestERKNS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEjbE3$_0FvRS8_EEE
- __ZTINSt3__120__shared_ptr_emplaceI14SipAuthPatInfoNS_9allocatorIS1_EEEE
- __ZTINSt3__120__shared_ptr_emplaceI16SipAuthPatClientNS_9allocatorIS1_EEEE
- __ZTINSt3__120__shared_ptr_emplaceI21ExtensionDeserializerNS_9allocatorIS1_EEEE
- __ZTINSt3__120__shared_ptr_emplaceIN12_GLOBAL__N_130RCSPATRequestResponseEventImplENS_9allocatorIS2_EEEE
- __ZTIZN21SipRegistrationClient19continueSendRequestERKNSt3__112basic_stringIcNS0_11char_traitsIcEENS0_9allocatorIcEEEEjbE3$_0
- __ZTS14SipAuthPatInfo
- __ZTS16SipAuthPatClient
- __ZTSN12_GLOBAL__N_130RCSPATRequestResponseEventImplE
- __ZTSN3ims9analytics26RCSPATRequestResponseEventE
- __ZTSNSt3__110__function6__funcIZN21SipRegistrationClient19continueSendRequestERKNS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEjbE3$_0FvRS8_EEE
- __ZTSNSt3__120__shared_ptr_emplaceI14SipAuthPatInfoNS_9allocatorIS1_EEEE
- __ZTSNSt3__120__shared_ptr_emplaceI16SipAuthPatClientNS_9allocatorIS1_EEEE
- __ZTSNSt3__120__shared_ptr_emplaceI21ExtensionDeserializerNS_9allocatorIS1_EEEE
- __ZTSNSt3__120__shared_ptr_emplaceIN12_GLOBAL__N_130RCSPATRequestResponseEventImplENS_9allocatorIS2_EEEE
- __ZTSZN21SipRegistrationClient19continueSendRequestERKNSt3__112basic_stringIcNS0_11char_traitsIcEENS0_9allocatorIcEEEEjbE3$_0
- __ZTV14SipAuthPatInfo
- __ZTV16SipAuthPatClient
- __ZTVN12_GLOBAL__N_130RCSPATRequestResponseEventImplE
- __ZTVNSt3__110__function6__funcIZN21SipRegistrationClient19continueSendRequestERKNS_12basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEEEjbE3$_0FvRS8_EEE
- __ZTVNSt3__120__shared_ptr_emplaceI14SipAuthPatInfoNS_9allocatorIS1_EEEE
- __ZTVNSt3__120__shared_ptr_emplaceI16SipAuthPatClientNS_9allocatorIS1_EEEE
- __ZTVNSt3__120__shared_ptr_emplaceI21ExtensionDeserializerNS_9allocatorIS1_EEEE
- __ZTVNSt3__120__shared_ptr_emplaceIN12_GLOBAL__N_130RCSPATRequestResponseEventImplENS_9allocatorIS2_EEEE
- __ZThn32_N15AnalyticsLogger27logLazuliPATRequestResponseERKN3ims9analytics25RCSPATRequestResponseInfoE
- __ZZN21SipRegistrationClient19continueSendRequestERKNSt3__112basic_stringIcNS0_11char_traitsIcEENS0_9allocatorIcEEEEjbEN3$_0D1Ev
- ___block_descriptor_72_ea8_32s40s48s56r_e22_v16?0"NSDictionary"8l
CStrings:
+ "\",qop=\"\",algorithm=\""
+ "\",realm=\""
+ "%{private, mask.hash}sTransient registration with reason %{public}s"
+ "%{private, mask.hash}scontinueSendRequest(): seqCnt=%u sendRequest..."
+ "/^sdk/usr/local/include/google/protobuf/repeated_field.h"
+ "Digest nonce=\""
+ "[ERROR]  %{private, mask.hash}sInvalid auth params: nonce=%s realm=%s algo=%s"
+ "[ERROR]  %{private, mask.hash}sUnable to create response"
- " size "
- "%{private, mask.hash}sRandom delay %ums before sending register"
- "%{private, mask.hash}scontinueSendRequest(): seqCnt=%u delayed=%{BOOL}d sendRequest..."
- ".generateTokenReq"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/usr/local/include/google/protobuf/repeated_field.h"
- "Async operations in progress"
- "IsSuccessful"
- "RCSPATRequestResponse"
- "SipAuthPatClient"
- "TokenFetchToSendDelayTimer"
- "[DEBUG]  %{private, mask.hash}sAdding default digest auth"
- "[DEBUG]  %{private, mask.hash}sAnalyticsLogger::logLazuliPATRequestResponse type=%u"
- "[DEBUG]  %{private, mask.hash}sCreating PAT auth client. replacing=%{BOOL}d actualPR=%{BOOL}d intendedPR=%{BOOL}d"
- "[DEBUG]  %{private, mask.hash}sCreating normal auth client. replacing=%{BOOL}d actualPR=%{BOOL}d intendedPR=%{BOOL}d"
- "[DEBUG]  %{private, mask.hash}sPAT auth clear"
- "[DEBUG]  %{private, mask.hash}sPAT auth init"
- "[DEBUG]  %{private, mask.hash}sPAT key provided by SIP header"
- "[DEBUG]  %{private, mask.hash}sProcessing 401 sequence=%u"
- "[DEBUG]  %{private, mask.hash}sProcessing push params sequence=%u"
- "[DEBUG]  %{private, mask.hash}sProcessing sequence=%u"
- "[DEBUG]  %{private, mask.hash}sPush triggered registration with auth params, but we connected without private relay. Continuing traditional registration"
- "[DEBUG]  %{private, mask.hash}sRequesting tokens"
- "[DEBUG]  %{private, mask.hash}sSigning blob of length=%zu with keyRefLength=%zu"
- "[DEBUG]  %{private, mask.hash}schallenge isLazuliEnabled=%d keyRefLength=%zu"
- "[DEBUG]  %{private, mask.hash}sextensions header declares %hu tlvs.  deserializing..."
- "[DEBUG]  %{private, mask.hash}signoring tlv type %hu size %zu"
- "[DEBUG]  %{private, mask.hash}snew auth digest challenge: %s"
- "[DEBUG]  %{private, mask.hash}sscheme info %s"
- "[DEBUG]  %{private, mask.hash}sstart authenticated registration"
- "[DEBUG]  %{private, mask.hash}strigger spam athm tokenrequest generation (sequence=%u. registrationClientSequence=%u)"
- "[DEBUG]  %{private, mask.hash}susing tlv type %hu size %zu"
- "[ERROR]  %{private, mask.hash}sAttestationPrivateKey is EMPTY!!"
- "[ERROR]  %{private, mask.hash}sAuth challenge timeout"
- "[ERROR]  %{private, mask.hash}sCan't start authenticated registration without a challenge source"
- "[ERROR]  %{private, mask.hash}sContinuing without PAT & Reputation tokens"
- "[ERROR]  %{private, mask.hash}sInvalid ATHM Spam TokenResponse in push. Unable to skip unauthorized REGISTER"
- "[ERROR]  %{private, mask.hash}sInvalid PAT challenge in push. Unable to skip unauthorized REGISTER"
- "[ERROR]  %{private, mask.hash}sInvalid auth params: nonce=%s realm=%s algo=%s challenge=%s resp=%s"
- "[ERROR]  %{private, mask.hash}sInvalid scheme type"
- "[ERROR]  %{private, mask.hash}sSIP %u response didn't contain a valid Digest header"
- "[ERROR]  %{private, mask.hash}sSIP %u response didn't contain a valid PrivateToken header"
- "[ERROR]  %{private, mask.hash}sSpam ATHM TokenResponse empty"
- "[ERROR]  %{private, mask.hash}sUnable to continue authenticated registration: isLazuliEnabled=%{BOOL}d keyRefLength=%zu usingSignedDigest=%{BOOL}d"
- "[ERROR]  %{private, mask.hash}sWork pending at clear athm=%{bool}d pat=%{bool}d rep=%{bool}d"
- "[ERROR]  %{private, mask.hash}sbase64 decode error athm spam tokenresponse: %s size %zu"
- "[ERROR]  %{private, mask.hash}sbase64 decode error pat challenge: %s size %zu"
- "[ERROR]  %{private, mask.hash}sbase64 decode error pat key: %s size=%zu"
- "[ERROR]  %{private, mask.hash}sdeserialize error extensions: %s"
- "[ERROR]  %{private, mask.hash}sno TLVs"
- "[ERROR]  %{private, mask.hash}sno auth response"
- "[ERROR]  %{private, mask.hash}sno challenge header"
- "[ERROR]  %{private, mask.hash}sunauthenticated digest request is null"
- "[ERROR]  Expected size %hu but only %zu remain"
- "[ERROR]  Invalid TLV type 0x%hx"
- "base64 decode error athm spam tokenresponse: "
- "base64 decode error pat challenge: "
- "com.apple.ipTelephony.RCS."
- "no auth response"
- "no challenge header"
- "ser"
```
