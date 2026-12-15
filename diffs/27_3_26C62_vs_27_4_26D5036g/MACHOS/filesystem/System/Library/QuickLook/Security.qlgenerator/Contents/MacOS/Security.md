## Security

> `/System/Library/QuickLook/Security.qlgenerator/Contents/MacOS/Security`

```diff

-55222.60.2.0.0
-  __TEXT.__text: 0x32f4
-  __TEXT.__auth_stubs: 0x370
-  __TEXT.__objc_stubs: 0x8a0
-  __TEXT.__cstring: 0xa65
-  __TEXT.__const: 0x1c
-  __TEXT.__objc_methname: 0x531
-  __TEXT.__unwind_info: 0x100
-  __DATA_CONST.__const: 0xc0
-  __DATA_CONST.__cfstring: 0x1080
+55222.80.2.0.0
+  __TEXT.__text: 0x5bc0
+  __TEXT.__auth_stubs: 0x470
+  __TEXT.__objc_stubs: 0xce0
+  __TEXT.__cstring: 0xe00
+  __TEXT.__ustring: 0x4
+  __TEXT.__const: 0x68
+  __TEXT.__objc_methname: 0x86b
+  __TEXT.__unwind_info: 0x1a8
+  __DATA_CONST.__const: 0x1c0
+  __DATA_CONST.__cfstring: 0x19c0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__auth_got: 0x1c0
-  __DATA_CONST.__got: 0xf0
-  __DATA.__objc_selrefs: 0x228
+  __DATA_CONST.__objc_arraydata: 0x90
+  __DATA_CONST.__objc_arrayobj: 0x18
+  __DATA_CONST.__auth_got: 0x240
+  __DATA_CONST.__got: 0x150
+  __DATA.__objc_selrefs: 0x338
+  __DATA.__bss: 0x58
   - /System/Library/Frameworks/ApplicationServices.framework/Versions/A/ApplicationServices
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics

   - /System/Library/Frameworks/SecurityInterface.framework/Versions/A/SecurityInterface
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 34
-  Symbols:   122
-  CStrings:  203
+  Functions: 76
+  Symbols:   152
+  CStrings:  313
 
Symbols:
+ _CMSDecoderCopyAllCerts
+ _CMSDecoderCreate
+ _CMSDecoderFinalizeMessage
+ _CMSDecoderUpdateMessage
+ _OBJC_CLASS_$_NSArray
+ _OBJC_CLASS_$_NSConstantArray
+ _OBJC_CLASS_$_NSDate
+ _OBJC_CLASS_$_NSLocale
+ _OBJC_CLASS_$_NSMutableCharacterSet
+ _OBJC_CLASS_$_NSTimeZone
+ _OBJC_CLASS_$_NSURL
+ _SecCertificateCopyData
+ _SecCertificateCopyExtendedKeyUsage
+ _SecCertificateCopyLocalizedProperties
+ _SecCertificateCopySubjectSummary
+ _SecCertificateCreateWithData
+ _SecCertificateGetKeyUsage
+ _SecCertificateIsCA
+ _SecCertificateIsSelfSigned
+ __NSConcreteGlobalBlock
+ ___NSArray0__struct
+ _dispatch_once
+ _kSecPropertyKeyLabel
+ _kSecPropertyKeyLocalizedLabel
+ _kSecPropertyKeyType
+ _kSecPropertyKeyValue
+ _kSecPropertyTypeSection
+ _kSecPropertyTypeString
+ _memcmp
+ _objc_enumerationMutation
+ _objc_opt_class
+ _objc_opt_isKindOfClass
+ _objc_retain
- _OBJC_CLASS_$_SFCertificateData
- _SecCertificateGetTypeID
- _SecKeychainItemImport
CStrings:
+ " %02X"
+ "%02X"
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
+ "CERTIFICATE"
+ "Certificate"
+ "Critical"
+ "Derive"
+ "Encrypt"
+ "Fingerprints"
+ "Issuer Name"
+ "Issuer Unique ID"
+ "Key Size"
+ "Key Usage"
+ "OID"
+ "PKCS7"
+ "Public Key Algorithm"
+ "Public Key Data"
+ "Public Key Info"
+ "Public Key Size"
+ "Reserved"
+ "Serial Number"
+ "Signature Algorithm"
+ "Signature Data"
+ "Subject Name"
+ "Subject Unique ID"
+ "TRUSTED CERTIFICATE"
+ "Unknown"
+ "Unparsed Parameters"
+ "Usage"
+ "Validity Period"
+ "Verify"
+ "Version"
+ "Wrap"
+ "X509 CERTIFICATE"
+ "absoluteString"
+ "addObjectsFromArray:"
+ "array"
+ "arrayWithArray:"
+ "arrayWithCapacity:"
+ "arrayWithObjects:count:"
+ "autoupdatingCurrentLocale"
+ "base64EncodedStringWithOptions:"
+ "bundleWithPath:"
+ "characterSetWithRange:"
+ "com.apple.security"
+ "com.apple.securityfoundation"
+ "componentsJoinedByString:"
+ "controlCharacterSet"
+ "copy"
+ "countByEnumeratingWithState:objects:count:"
+ "description"
+ "dictionaryWithObjects:forKeys:count:"
+ "firstObject"
+ "formUnionWithCharacterSet:"
+ "illegalCharacterSet"
+ "indent"
+ "indexOfObject:"
+ "initWithBase64EncodedString:options:"
+ "initWithData:encoding:"
+ "integerValue"
+ "isEqual:"
+ "key"
+ "kind"
+ "label"
+ "localTimeZone"
+ "localizedStringWithFormat:"
+ "newlineCharacterSet"
+ "numberWithInteger:"
+ "q24@?0@8@16"
+ "rangeOfCharacterFromSet:options:range:"
+ "rangeOfString:"
+ "rangeOfString:options:range:"
+ "removeObjectAtIndex:"
+ "removeObjectIdenticalTo:"
+ "replaceCharactersInRange:withString:"
+ "setLocale:"
+ "setTimeZone:"
+ "sortedArrayWithOptions:usingComparator:"
+ "stringByAddingPercentEncodingWithAllowedCharacters:"
+ "stringByAppendingString:"
+ "stringValue"
+ "stringWithCapacity:"
+ "subdataWithRange:"
+ "substringToIndex:"
+ "v8@?0"
+ "value"
+ "�"
- "Public Key"
- "certTitleIndex"
- "contentAtIndex:"
- "indentAtIndex:"
- "initWithCertificate:"
- "isRootCertificate"
- "labelAtIndex:"
- "numLines"
- "setString:"
- "string"
```
