## CoreRepairCore

> `/System/Library/PrivateFrameworks/CoreRepairCore.framework/Versions/A/CoreRepairCore`

```diff

-1307.60.23.0.0
-  __TEXT.__text: 0x8693c
-  __TEXT.__objc_methlist: 0x477c
+1307.80.9.0.0
+  __TEXT.__text: 0x889ec
+  __TEXT.__objc_methlist: 0x480c
   __TEXT.__const: 0x896
-  __TEXT.__cstring: 0x69e9
-  __TEXT.__oslogstring: 0xa2eb
-  __TEXT.__gcc_except_tab: 0x1984
-  __TEXT.__unwind_info: 0x2348
+  __TEXT.__cstring: 0x6cd5
+  __TEXT.__oslogstring: 0xa460
+  __TEXT.__gcc_except_tab: 0x1a34
+  __TEXT.__unwind_info: 0x23b8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x290
-  __DATA_CONST.__objc_classlist: 0x2e8
+  __DATA_CONST.__const: 0x2c0
+  __DATA_CONST.__objc_classlist: 0x2f0
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0x70
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x29b8
+  __DATA_CONST.__objc_selrefs: 0x2a28
   __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__objc_superrefs: 0x1c8
   __DATA_CONST.__objc_arraydata: 0x7b8
-  __DATA_CONST.__got: 0x580
-  __AUTH_CONST.__const: 0x1400
-  __AUTH_CONST.__cfstring: 0x7a40
-  __AUTH_CONST.__objc_const: 0x67d8
+  __DATA_CONST.__got: 0x598
+  __AUTH_CONST.__const: 0x1460
+  __AUTH_CONST.__cfstring: 0x7d80
+  __AUTH_CONST.__objc_const: 0x6868
   __AUTH_CONST.__objc_intobj: 0x3a8
   __AUTH_CONST.__objc_dictobj: 0x320
   __AUTH_CONST.__objc_arrayobj: 0x528
-  __AUTH_CONST.__auth_got: 0xae0
-  __AUTH.__objc_data: 0x1450
+  __AUTH_CONST.__auth_got: 0xaf8
+  __AUTH.__objc_data: 0x14a0
   __DATA.__objc_ivar: 0x3bc
   __DATA.__data: 0x658
   __DATA.__bss: 0x1d8

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libamsupport.dylib
   - /usr/lib/libauthinstall.dylib
+  - /usr/lib/libcompression.dylib
   - /usr/lib/libimage4.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 2620
-  Symbols:   621
-  CStrings:  2376
+  Functions: 2645
+  Symbols:   635
+  CStrings:  2414
 
Symbols:
+ _CRAST2AuthenticationErrorDomain
+ _OBJC_CLASS_$_CRAST2Authentication
+ _OBJC_METACLASS_$_CRAST2Authentication
+ _SecCertificateGetTypeID
+ _SecKeyCreateSignature
+ _compression_encode_buffer
+ _kCFBundleVersionKey
+ _kCRAST2HeaderCert
+ _kCRAST2HeaderSignature
+ _kCRAST2HeaderTime
+ _kCRAST2HeaderUserAgent
+ _kCRAST2HeaderVersion
+ _kMAOptionsBAAOIDProductType
+ _kSecKeyAlgorithmECDSASignatureMessageX962SHA256
CStrings:
+ "%02x"
+ "%@=%@"
+ "%lld"
+ "%s: DeviceIdentity failed: %@"
+ "%s: DeviceIdentity timed out after %llds"
+ "%s: Failed to encode certificate"
+ "%s: No certificates returned in certificates array"
+ "%s: Requesting BAA certificate from DeviceIdentity"
+ "%s: SecKeyCreateSignature failed: %@"
+ "%s: Successfully generated BAA authentication headers (time: %@)"
+ "+[CRAST2Authentication baaHeadersForBody:osVersion:error:]"
+ "+[CRAST2Authentication issueBAACredentials:certificates:error:]"
+ "-----END CERTIFICATE-----"
+ "."
+ "BuildVersion"
+ "CFBundleShortVersionString"
+ "Canonical string for digest: %@"
+ "DeviceClass"
+ "DeviceIdentity BAA issuance timed out after %llds"
+ "DeviceIdentity returned no private key"
+ "Failed to encode certificate for header"
+ "Failed to read defaults data: %@"
+ "No valid certificate returned by DeviceIdentity"
+ "No valid leaf certificate found in certificates"
+ "OS/%@; osVersion/%@ Device/%@; AST/1.7; BuildVersion/%@; %@/%@"
+ "OSVersion"
+ "ProductVersion"
+ "SecKeyCreateSignature failed"
+ "com.apple.corerepair.ast2auth"
+ "j9Th5smJpdztHwc+i39zIg"
+ "osVersion"
+ "unknown"
+ "v32@?0^{__SecKey=}8@\"NSArray\"16@\"NSError\"24"
+ "x-apple-baa-cert"
+ "x-apple-baa-sig"
+ "x-apple-baa-time"
+ "x-apple-baa-version"
+ "|"
```
