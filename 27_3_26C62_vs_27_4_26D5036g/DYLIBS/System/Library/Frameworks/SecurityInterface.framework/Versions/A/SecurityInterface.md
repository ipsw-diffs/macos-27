## SecurityInterface

> `/System/Library/Frameworks/SecurityInterface.framework/Versions/A/SecurityInterface`

```diff

-55222.60.2.0.0
-  __TEXT.__text: 0x1e090
-  __TEXT.__objc_methlist: 0x2a48
-  __TEXT.__const: 0x168
-  __TEXT.__gcc_except_tab: 0x4bc
-  __TEXT.__cstring: 0x2953
-  __TEXT.__oslogstring: 0x529
-  __TEXT.__ustring: 0x4
+55222.80.2.0.0
+  __TEXT.__text: 0x240f0
+  __TEXT.__objc_methlist: 0x2d20
+  __TEXT.__const: 0x1b0
+  __TEXT.__gcc_except_tab: 0x51c
+  __TEXT.__cstring: 0x32b1
+  __TEXT.__oslogstring: 0x58a
+  __TEXT.__ustring: 0x8
   __TEXT.__dlopen_cstrs: 0x12c
-  __TEXT.__unwind_info: 0xcd8
+  __TEXT.__unwind_info: 0xea8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x138
-  __DATA_CONST.__objc_classlist: 0x190
+  __DATA_CONST.__const: 0x2a8
+  __DATA_CONST.__objc_classlist: 0x198
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x23f8
+  __DATA_CONST.__objc_selrefs: 0x25b0
   __DATA_CONST.__objc_protorefs: 0x8
-  __DATA_CONST.__objc_superrefs: 0x140
-  __DATA_CONST.__objc_arraydata: 0x40
-  __DATA_CONST.__got: 0x4a8
-  __AUTH_CONST.__const: 0x3e0
-  __AUTH_CONST.__cfstring: 0x2840
-  __AUTH_CONST.__objc_const: 0x50c8
+  __DATA_CONST.__objc_superrefs: 0x148
+  __DATA_CONST.__objc_arraydata: 0xd0
+  __DATA_CONST.__got: 0x550
+  __AUTH_CONST.__const: 0x530
+  __AUTH_CONST.__cfstring: 0x37c0
+  __AUTH_CONST.__objc_const: 0x5538
   __AUTH_CONST.__objc_intobj: 0x78
   __AUTH_CONST.__objc_dictobj: 0x78
-  __AUTH_CONST.__auth_got: 0x468
-  __AUTH.__objc_data: 0xfa0
-  __DATA.__objc_ivar: 0x534
-  __DATA.__data: 0x200
-  __DATA.__bss: 0x180
+  __AUTH_CONST.__objc_arrayobj: 0x18
+  __AUTH_CONST.__auth_got: 0x520
+  __AUTH.__objc_data: 0xff0
+  __DATA.__objc_ivar: 0x5ac
+  __DATA.__data: 0x208
+  __DATA.__bss: 0x1e0
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit
   - /System/Library/Frameworks/CoreAudio.framework/Versions/A/CoreAudio
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 960
-  Symbols:   2880
-  CStrings:  416
+  Functions: 1084
+  Symbols:   3163
+  CStrings:  547
 
Symbols:
+ +[SFCertificateView _attributedCertificateNameForDisplayData:showsStatus:showsIssuer:selected:prefix:]
+ +[SFCertificateView _certificateLabelStringForCertificate:]
+ +[SFCertificateView _certificateNameDictionaryForDisplayData:showsIssuer:selected:]
+ -[SFCertificateDisplayData _evaluateStatus]
+ -[SFCertificateDisplayData _initWithCertificate:]
+ -[SFCertificateDisplayData _rowAtIndex:]
+ -[SFCertificateDisplayData _rows]
+ -[SFCertificateDisplayData _statusFromTrustEvaluation]
+ -[SFCertificateDisplayData _statusFromTrustSettingsInDomain:mixed:names:]
+ -[SFCertificateDisplayData authorityString]
+ -[SFCertificateDisplayData certStatus]
+ -[SFCertificateDisplayData certificate]
+ -[SFCertificateDisplayData contentAtIndex:]
+ -[SFCertificateDisplayData dealloc]
+ -[SFCertificateDisplayData derData]
+ -[SFCertificateDisplayData existsInKeychain:path:]
+ -[SFCertificateDisplayData expirationString]
+ -[SFCertificateDisplayData expired]
+ -[SFCertificateDisplayData indentAtIndex:]
+ -[SFCertificateDisplayData initWithCertificate:trust:]
+ -[SFCertificateDisplayData initWithLegacyCertificateData:]
+ -[SFCertificateDisplayData isAuthorityCertificate]
+ -[SFCertificateDisplayData isDNSNameAtIndex:]
+ -[SFCertificateDisplayData isExtensionAtIndex:]
+ -[SFCertificateDisplayData isLeafCertificate]
+ -[SFCertificateDisplayData isRootCertificate]
+ -[SFCertificateDisplayData isSectionAtIndex:]
+ -[SFCertificateDisplayData isSerialNumberAtIndex:]
+ -[SFCertificateDisplayData isValid]
+ -[SFCertificateDisplayData issuerName]
+ -[SFCertificateDisplayData labelAtIndex:]
+ -[SFCertificateDisplayData legacyCertificateDataUsingPlaceholder:]
+ -[SFCertificateDisplayData legacyCertificateData]
+ -[SFCertificateDisplayData numLines]
+ -[SFCertificateDisplayData pemEncodedText]
+ -[SFCertificateDisplayData policies]
+ -[SFCertificateDisplayData policyNames]
+ -[SFCertificateDisplayData policyString]
+ -[SFCertificateDisplayData setAccessed:]
+ -[SFCertificateDisplayData setLeaf:]
+ -[SFCertificateDisplayData setLegacyPlaceholder:]
+ -[SFCertificateDisplayData setPolicies:]
+ -[SFCertificateDisplayData setTrust:]
+ -[SFCertificateDisplayData setTrustDomain:]
+ -[SFCertificateDisplayData setTrustValues:]
+ -[SFCertificateDisplayData statusString]
+ -[SFCertificateDisplayData tabDelimitedText]
+ -[SFCertificateDisplayData title]
+ -[SFCertificateDisplayData trustChanged]
+ -[SFCertificateDisplayData trustDomain]
+ -[SFCertificateDisplayData trustValuesForDomain:cached:]
+ -[SFCertificateDisplayData trustValues]
+ -[SFCertificateDisplayData trust]
+ -[SFCertificateDisplayData wasAccessed]
+ -[SFCertificateDisplayData wrapsLegacyCertificateData:]
+ -[SFCertificatePanel(Accessors) _certModelArray]
+ -[SFCertificatePanel(Private) _modelAtIndex:]
+ -[SFCertificateTrustPanel(Private) _prepareTrustSave]
+ -[SFCertificateTrustPanel(Private) _qwacModelArray]
+ -[SFCertificateView _certificateDisplayData]
+ -[SFCertificateView _setCertificateDisplayData:]
+ -[SFChooseIdentityPanel(Private) _modelAtIndex:]
+ GCC_except_table102
+ GCC_except_table20
+ GCC_except_table72
+ _CFArrayGetTypeID
+ _CMSDecoderCopyAllCerts
+ _CMSDecoderCreate
+ _CMSDecoderFinalizeMessage
+ _CMSDecoderUpdateMessage
+ _CSSMOID_APPLE_ISIGN
+ _CSSMOID_APPLE_TP_APPLEID_SHARING
+ _CSSMOID_APPLE_TP_CODE_SIGNING
+ _CSSMOID_APPLE_TP_CSR_GEN
+ _CSSMOID_APPLE_TP_EAP
+ _CSSMOID_APPLE_TP_ICHAT
+ _CSSMOID_APPLE_TP_IP_SEC
+ _CSSMOID_APPLE_TP_LOCAL_CERT_GEN
+ _CSSMOID_APPLE_TP_PACKAGE_SIGNING
+ _CSSMOID_APPLE_TP_PKINIT_CLIENT
+ _CSSMOID_APPLE_TP_PKINIT_SERVER
+ _CSSMOID_APPLE_TP_RESOURCE_SIGN
+ _CSSMOID_APPLE_TP_REVOCATION
+ _CSSMOID_APPLE_TP_REVOCATION_CRL
+ _CSSMOID_APPLE_TP_REVOCATION_OCSP
+ _CSSMOID_APPLE_TP_SW_UPDATE_SIGNING
+ _CSSMOID_APPLE_TP_TIMESTAMPING
+ _OBJC_CLASS_$_NSConstantArray
+ _OBJC_CLASS_$_NSDate
+ _OBJC_CLASS_$_NSDateFormatter
+ _OBJC_CLASS_$_NSLocale
+ _OBJC_CLASS_$_NSMutableCharacterSet
+ _OBJC_CLASS_$_NSTimeZone
+ _OBJC_CLASS_$_SFCertificateDisplayData
+ _OBJC_IVAR_$_SFCertificateDisplayData._accessed
+ _OBJC_IVAR_$_SFCertificateDisplayData._certStatus
+ _OBJC_IVAR_$_SFCertificateDisplayData._certificate
+ _OBJC_IVAR_$_SFCertificateDisplayData._didReadIssuerName
+ _OBJC_IVAR_$_SFCertificateDisplayData._didReadTitle
+ _OBJC_IVAR_$_SFCertificateDisplayData._expirationString
+ _OBJC_IVAR_$_SFCertificateDisplayData._isCA
+ _OBJC_IVAR_$_SFCertificateDisplayData._isLeaf
+ _OBJC_IVAR_$_SFCertificateDisplayData._isRoot
+ _OBJC_IVAR_$_SFCertificateDisplayData._issuerName
+ _OBJC_IVAR_$_SFCertificateDisplayData._legacyData
+ _OBJC_IVAR_$_SFCertificateDisplayData._legacyPlaceholder
+ _OBJC_IVAR_$_SFCertificateDisplayData._notAfter
+ _OBJC_IVAR_$_SFCertificateDisplayData._notBefore
+ _OBJC_IVAR_$_SFCertificateDisplayData._policies
+ _OBJC_IVAR_$_SFCertificateDisplayData._policiesAreDefault
+ _OBJC_IVAR_$_SFCertificateDisplayData._policyNames
+ _OBJC_IVAR_$_SFCertificateDisplayData._rows
+ _OBJC_IVAR_$_SFCertificateDisplayData._statusString
+ _OBJC_IVAR_$_SFCertificateDisplayData._title
+ _OBJC_IVAR_$_SFCertificateDisplayData._trust
+ _OBJC_IVAR_$_SFCertificateDisplayData._trustChanged
+ _OBJC_IVAR_$_SFCertificateDisplayData._trustDomain
+ _OBJC_IVAR_$_SFCertificateDisplayData._trustValues
+ _OBJC_IVAR_$_SFCertificatePanel_ivars._certModelArray
+ _OBJC_IVAR_$_SFCertificateTrustPanel_ivars._qwacModelArray
+ _OBJC_IVAR_$_SFCertificateTrustPanel_ivars._saveAlwaysTrusts
+ _OBJC_IVAR_$_SFCertificateTrustPanel_ivars._saveCertDataArray
+ _OBJC_IVAR_$_SFCertificateTrustPanel_ivars._saveSelectedIndex
+ _OBJC_IVAR_$_SFCertificateView_ivars._model
+ _OBJC_IVAR_$_SFCertificateView_ivars._serialNumberGridRow
+ _OBJC_IVAR_$_SFChooseIdentityPanel_ivars._certModelArray
+ _OBJC_METACLASS_$_SFCertificateDisplayData
+ _SFCFAddRow
+ _SFCFAlgorithmRows
+ _SFCFAppendCMSCertificates
+ _SFCFAppendCertificate
+ _SFCFAppendCollapsedSection
+ _SFCFAppendRows
+ _SFCFCertificatesFromData
+ _SFCFDataHasBytes
+ _SFCFEscapingInvisibles
+ _SFCFEscapingInvisibles.invisibles
+ _SFCFEscapingInvisibles.noneAllowed
+ _SFCFEscapingInvisibles.onceToken
+ _SFCFExtensionRank
+ _SFCFExtensionRank.onceToken
+ _SFCFExtensionRank.order
+ _SFCFFullDateFormatter.formatter
+ _SFCFFullDateFormatter.onceToken
+ _SFCFFullDateString
+ _SFCFHexString
+ _SFCFIsCA
+ _SFCFIsExtensionSection
+ _SFCFIsRoot
+ _SFCFIssuer
+ _SFCFKeyUsageString.anyUsage
+ _SFCFKeyUsageString.appleSystemIdentity
+ _SFCFKeyUsageString.clientAuth
+ _SFCFKeyUsageString.codeSigning
+ _SFCFKeyUsageString.emailProtection
+ _SFCFKeyUsageString.ocspSigning
+ _SFCFKeyUsageString.pkinitClient
+ _SFCFKeyUsageString.pkinitKDC
+ _SFCFKeyUsageString.serverAuth
+ _SFCFKeyUsageString.timeStamping
+ _SFCFLocalizedString
+ _SFCFPEMString
+ _SFCFParametersProperty
+ _SFCFPropertyChildren
+ _SFCFPropertyKey
+ _SFCFPropertyLabel
+ _SFCFRows
+ _SFCFSecurityFoundationBundle.bundle
+ _SFCFSecurityFoundationBundle.onceToken
+ _SFCFSecurityString
+ _SFCFSecurityString.bundle
+ _SFCFSecurityString.onceToken
+ _SFCFStringForData
+ _SFCFStringForKeyBytes
+ _SFCFStringForValue
+ _SFCFTakeProperty
+ _SFCFTitle
+ _SFCertificateCopyBasicPolicy
+ _SFCertificateCreateTrust
+ _SFCertificateDetailAtIndex
+ _SFCertificateDisplayDataForLegacyData
+ _SFCertificateDisplayDataKey
+ _SFCertificateDisplayDataLog.log
+ _SFCertificateDisplayDataLog.onceToken
+ _SFCertificateLegacyDataAtIndex
+ _SFCertificatePoliciesEqual
+ _SFCertificatePolicyHasOid
+ _SFCertificatePolicyName.names
+ _SFCertificateUpdateLegacyArray
+ _SecCertificateCopyData
+ _SecCertificateCopyExtendedKeyUsage
+ _SecCertificateCopyLocalizedProperties
+ _SecCertificateCopySerialNumberData
+ _SecCertificateCreateWithData
+ _SecCertificateGetKeyUsage
+ _SecCertificateIsCA
+ _SecCertificateIsSelfSigned
+ _SecCertificateNotValidAfter
+ _SecCertificateNotValidBefore
+ _SecKeychainItemCopyKeychain
+ _SecTrustCopyFilteredDetails
+ _SecTrustCreateWithCertificates
+ _SecTrustEvaluateWithError
+ _SecTrustGetVerifyTime
+ _SecTrustSetOptions
+ __OBJC_$_INSTANCE_METHODS_SFCertificateDisplayData
+ __OBJC_$_INSTANCE_VARIABLES_SFCertificateDisplayData
+ __OBJC_$_PROP_LIST_SFCertificateDisplayData
+ __OBJC_CLASS_RO_$_SFCertificateDisplayData
+ __OBJC_METACLASS_RO_$_SFCertificateDisplayData
+ ___47-[SFCertificatePanel(Accessors) _certDataArray]_block_invoke
+ ___50-[SFChooseIdentityPanel(Accessors) _certDataArray]_block_invoke
+ ___73-[SFCertificateDisplayData _statusFromTrustSettingsInDomain:mixed:names:]_block_invoke
+ ___SFCFAppendRowsInLegacyLayout_block_invoke
+ ___SFCFEscapingInvisibles_block_invoke
+ ___SFCFExtensionRank_block_invoke
+ ___SFCFFullDateFormatter_block_invoke
+ ___SFCFSecurityFoundationBundle_block_invoke
+ ___SFCFSecurityString_block_invoke
+ ___SFCertificateDisplayDataLog_block_invoke
+ ___block_descriptor_32_e11_q24?0816l
+ ___block_descriptor_32_e8_B16?08l
+ ___block_descriptor_72_e8_32o40r48r56r64r_e22_v16?0"NSDictionary"8l
+ ___copy_helper_block_e8_32o40r48r56r64r
+ ___destroy_helper_block_e8_32o40r48r56r64r
+ _kSecAttrSerialNumber
+ _kSecMatchLimit
+ _kSecMatchLimitAll
+ _kSecMatchSearchList
+ _kSecPolicyCheckAnchorTrusted
+ _kSecPolicyCheckBasicConstraints
+ _kSecPolicyCheckBasicConstraintsCA
+ _kSecPolicyCheckMissingIntermediate
+ _kSecPolicyCheckNotCA
+ _kSecPolicyOid
+ _kSecPropertyKeyLocalizedLabel
+ _kSecReturnRef
+ _objc_getAssociatedObject
+ _objc_msgSend$_attributedCertificateNameForDisplayData:showsStatus:showsIssuer:selected:prefix:
+ _objc_msgSend$_certModelArray
+ _objc_msgSend$_certificateDisplayData
+ _objc_msgSend$_certificateLabelStringForCertificate:
+ _objc_msgSend$_certificateNameDictionaryForDisplayData:showsIssuer:selected:
+ _objc_msgSend$_evaluateStatus
+ _objc_msgSend$_initWithCertificate:
+ _objc_msgSend$_modelAtIndex:
+ _objc_msgSend$_prepareTrustSave
+ _objc_msgSend$_qwacModelArray
+ _objc_msgSend$_rowAtIndex:
+ _objc_msgSend$_rows
+ _objc_msgSend$_setCertificateDisplayData:
+ _objc_msgSend$_statusFromTrustEvaluation
+ _objc_msgSend$_statusFromTrustSettingsInDomain:mixed:names:
+ _objc_msgSend$absoluteString
+ _objc_msgSend$arrayWithObjects:
+ _objc_msgSend$autoupdatingCurrentLocale
+ _objc_msgSend$base64EncodedStringWithOptions:
+ _objc_msgSend$characterSetWithRange:
+ _objc_msgSend$componentsJoinedByString:
+ _objc_msgSend$controlCharacterSet
+ _objc_msgSend$copy
+ _objc_msgSend$dateWithTimeIntervalSinceReferenceDate:
+ _objc_msgSend$derData
+ _objc_msgSend$description
+ _objc_msgSend$firstObject
+ _objc_msgSend$formUnionWithCharacterSet:
+ _objc_msgSend$illegalCharacterSet
+ _objc_msgSend$initWithBase64EncodedString:options:
+ _objc_msgSend$initWithCertificate:trust:
+ _objc_msgSend$initWithCertificate:trust:parse:
+ _objc_msgSend$initWithFormat:
+ _objc_msgSend$initWithLegacyCertificateData:
+ _objc_msgSend$isDNSNameAtIndex:
+ _objc_msgSend$isEqualToData:
+ _objc_msgSend$isExtensionAtIndex:
+ _objc_msgSend$isLeafCertificate
+ _objc_msgSend$isSectionAtIndex:
+ _objc_msgSend$isSerialNumberAtIndex:
+ _objc_msgSend$isValid
+ _objc_msgSend$issuerName
+ _objc_msgSend$legacyCertificateData
+ _objc_msgSend$legacyCertificateDataUsingPlaceholder:
+ _objc_msgSend$localTimeZone
+ _objc_msgSend$localizedDescription
+ _objc_msgSend$newlineCharacterSet
+ _objc_msgSend$pemEncodedText
+ _objc_msgSend$rangeOfCharacterFromSet:options:range:
+ _objc_msgSend$rangeOfString:options:range:
+ _objc_msgSend$removeObjectAtIndex:
+ _objc_msgSend$removeObjectIdenticalTo:
+ _objc_msgSend$setAccessed:
+ _objc_msgSend$setDateStyle:
+ _objc_msgSend$setLegacyPlaceholder:
+ _objc_msgSend$setLocale:
+ _objc_msgSend$setTimeStyle:
+ _objc_msgSend$setTimeZone:
+ _objc_msgSend$sortedArrayWithOptions:usingComparator:
+ _objc_msgSend$stringByAddingPercentEncodingWithAllowedCharacters:
+ _objc_msgSend$stringFromDate:
+ _objc_msgSend$subdataWithRange:
+ _objc_msgSend$tabDelimitedText
+ _objc_msgSend$trustPolicies
+ _objc_msgSend$wasAccessed
+ _objc_msgSend$wrapsLegacyCertificateData:
+ _objc_setAssociatedObject
- -[SFCertificateTrustPanel(Private) _qwacCertDataArray]
- GCC_except_table101
- GCC_except_table70
- _OBJC_IVAR_$_SFCertificateTrustPanel_ivars._qwacCertDataArray
- _OBJC_IVAR_$_SFCertificateView_ivars._certData
- _dnsNameString
- _objc_msgSend$_certDataArray
- _objc_msgSend$_certificateData
- _objc_msgSend$_dataAtIndex:
- _objc_msgSend$_qwacCertDataArray
- _objc_msgSend$_setCertificateData:
- _objc_msgSend$certData
- _objc_msgSend$certIssuerIndex
- _objc_msgSend$certSerialNumberIndex
- _objc_msgSend$certificateLabelString:
- _objc_msgSend$certificateNameDictionary:showsIssuer:selected:
- _objc_msgSend$createTrustWithCertificates:policy:trust:
- _objc_msgSend$extensionLabelString
- _objc_msgSend$initWithCertificate:
- _objc_msgSend$numCertFields
- _objc_msgSend$pemEncodedTextData
- _objc_msgSend$tabDelimitedTextData
CStrings:
+ "\r"
+ "\r%@\r"
+ "    "
+ " %02X"
+ "%02X"
+ "%@\t%@\r"
+ "%@\r"
+ "%@ \n%@"
+ "%@ ( %@ )"
+ "%@%@%@"
+ "%d bits"
+ "%d bytes : %@"
+ "( %@ )"
+ ", "
+ "-----"
+ "-----BEGIN "
+ "-----BEGIN CERTIFICATE-----\n%@\n-----END CERTIFICATE-----\n"
+ "-----END "
+ "/System/Library/Frameworks/SecurityFoundation.framework"
+ "1.3.6.1.5.5.7.1.1"
+ "1.3.6.1.5.5.7.1.11"
+ "1.3.6.1.5.5.7.1.3"
+ "2.16.840.1.113730.1.1"
+ "2.5.29.14"
+ "2.5.29.15"
+ "2.5.29.17"
+ "2.5.29.18"
+ "2.5.29.19"
+ "2.5.29.30"
+ "2.5.29.31"
+ "2.5.29.32"
+ "2.5.29.33"
+ "2.5.29.35"
+ "2.5.29.36"
+ "2.5.29.37"
+ "2.5.29.54"
+ "2.5.4.10"
+ "2.5.4.11"
+ "2.5.4.3"
+ "Algorithm"
+ "Any"
+ "Apple ID Sharing"
+ "Apple iSign"
+ "B16@?0@8"
+ "CERTIFICATE"
+ "Certificate Revocation (CRL)"
+ "Certificate Signing Request (CSR)"
+ "Code Signing"
+ "Critical"
+ "Derive"
+ "Encrypt"
+ "Expired: %@"
+ "Expires: %@"
+ "Extensible Authentication (EAP)"
+ "Extension"
+ "Failed to get the display data for the current cert."
+ "Fingerprints"
+ "IP Security (IPsec)"
+ "Intermediate certificate authority"
+ "Issued by: %@"
+ "Issuer Name"
+ "Issuer Unique ID"
+ "Kerberos Client"
+ "Kerberos Server"
+ "Key Size"
+ "Key Usage"
+ "Local Certificate Creation"
+ "OID"
+ "Online Certificate Status (OCSP)"
+ "PKCS7"
+ "Package Signing"
+ "Parameters"
+ "Policy count differs: %lu vs %lu"
+ "Public Key Algorithm"
+ "Public Key Data"
+ "Public Key Info"
+ "Public Key Size"
+ "Reserved"
+ "Resource Signing"
+ "Root certificate authority"
+ "SecTrustCopyPolicies returned %d"
+ "SecTrustSetOptions returned %d"
+ "Secure Mail (S/MIME)"
+ "Secure Sockets Layer (SSL)"
+ "Self-signed root certificate"
+ "Serial Number"
+ "Signature"
+ "Signature Algorithm"
+ "Signature Data"
+ "Software Update Signing"
+ "Subject Name"
+ "Subject Unique ID"
+ "TRUSTED CERTIFICATE"
+ "This certificate could not be verified"
+ "This certificate has an invalid issuer"
+ "This certificate has custom trust settings"
+ "This certificate has expired"
+ "This certificate has not been verified by a third party"
+ "This certificate is marked as not trusted for \\U201C%@\\U201D"
+ "This certificate is marked as not trusted for all users"
+ "This certificate is marked as not trusted for this account"
+ "This certificate is marked as trusted for \\U201C%@\\U201D"
+ "This certificate is marked as trusted for all users"
+ "This certificate is marked as trusted for this account"
+ "This certificate is not valid (expired root)"
+ "This certificate is not valid (issuer has incorrect basic constraints)"
+ "This certificate is not yet valid"
+ "This certificate is valid"
+ "This certificate was signed by an unknown authority"
+ "This certificate was signed by an untrusted issuer"
+ "This root certificate is not trusted"
+ "Time Stamping"
+ "Unknown"
+ "Unparsed Parameters"
+ "Usage"
+ "Validity Period"
+ "Verify"
+ "Version"
+ "Wrap"
+ "X.509 Basic Policy"
+ "X509 CERTIFICATE"
+ "certificate"
+ "com.apple.securityfoundation"
+ "iChat Security"
+ "indent"
+ "kind"
+ "label"
+ "lockClosing"
+ "lockOpening"
+ "none"
+ "q24@?0@8@16"
+ "v16@?0@\"NSDictionary\"8"
+ "value"
+ "�"
- "Failed to get a SFCertificateData for the current cert."
- "lock"
- "unlock"
```
