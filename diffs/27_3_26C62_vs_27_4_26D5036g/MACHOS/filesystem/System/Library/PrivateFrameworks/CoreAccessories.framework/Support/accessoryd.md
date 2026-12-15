## accessoryd

> `/System/Library/PrivateFrameworks/CoreAccessories.framework/Support/accessoryd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-1219.60.11.0.0
-  __TEXT.__text: 0x18d320
+1219.80.7.0.0
+  __TEXT.__text: 0x18dbe4
   __TEXT.__auth_stubs: 0x1860
   __TEXT.__objc_stubs: 0x90c0
   __TEXT.__objc_methlist: 0x6dec

   __TEXT.__objc_classname: 0xff5
   __TEXT.__objc_methname: 0xfb22
   __TEXT.__objc_methtype: 0x33a6
-  __TEXT.__cstring: 0xe9fa
-  __TEXT.__oslogstring: 0x388e7
+  __TEXT.__cstring: 0xea4e
+  __TEXT.__oslogstring: 0x38b9b
   __TEXT.__ustring: 0x232
-  __TEXT.__unwind_info: 0x6468
-  __DATA_CONST.__const: 0xa130
-  __DATA_CONST.__cfstring: 0x7660
+  __TEXT.__unwind_info: 0x64a0
+  __DATA_CONST.__const: 0xa180
+  __DATA_CONST.__cfstring: 0x76a0
   __DATA_CONST.__objc_classlist: 0x308
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x188

   __DATA_CONST.__objc_arrayobj: 0xd8
   __DATA_CONST.__objc_intobj: 0xf0
   __DATA_CONST.__auth_got: 0xc40
-  __DATA_CONST.__got: 0xc68
+  __DATA_CONST.__got: 0xc78
   __DATA_CONST.__auth_ptr: 0x90
   __DATA.__objc_const: 0xae90
   __DATA.__objc_selrefs: 0x3350
   __DATA.__objc_ivar: 0x77c
   __DATA.__objc_data: 0x1e50
   __DATA.__data: 0x1910
-  __DATA.__bss: 0xb90
+  __DATA.__bss: 0xb98
   __DATA.__common: 0x28
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsysdiagnose.dylib
-  Functions: 8268
-  Symbols:   9924
-  CStrings:  8660
+  Functions: 8285
+  Symbols:   9934
+  CStrings:  8673
 
Symbols:
+ /AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.4.Internal.sdk/usr/local/lib/libaks.a(der_utils.o)
+ /AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.4.Internal.sdk/usr/local/lib/libaks.a(libaks_internal.o)
+ /AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.4.Internal.sdk/usr/local/lib/libaks.a(libaks_ref_key.o)
+ _ACCBLEPairingConnectionCreateTimestampMsKey
+ _ACCBLEPairingEndpointCreateTimestampMsKey
+ __acc_properties_isReadOnlyKey
+ __acc_properties_setValueIfWritable
+ __audioProductCerts_endpoint_copyBoolValue
+ __audioProductCerts_endpoint_copyValidCertificateInfoType
+ _acc_connection2_getCreationTimestampMS
+ _acc_endpoint2_getCreationTimestampMS
+ _kCFACCProperties_Connection_CreateTimestampMs
+ _kCFACCProperties_Endpoint_CreateTimestampMs
- /AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/usr/local/lib/libaks.a(der_utils.o)
- /AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/usr/local/lib/libaks.a(libaks_internal.o)
- /AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/usr/local/lib/libaks.a(libaks_ref_key.o)
CStrings:
+ "%s: %@, AuthResponse[0] is not a dictionary !!!"
+ "%s: %@, malformed AuthResponse type, refusing to complete auth!"
+ "%s: %@, no currentAuthChallenge to compare against!"
+ "%s: AuthResponse Serial %@ is not a string, reject"
+ "%s: AuthResponse Type %@ is not in [0, %d), reject"
+ "%s: AuthResponse is not an array!"
+ "%s: AuthResponse[0] is not a dictionary!"
+ "IAPAppBTPairingConnectionCreateTimestampMs"
+ "IAPAppBTPairingEndpointCreateTimestampMs"
+ "PropertiesDidchange: %@, AuthSupported[%ld] is not a Type in [0, %d), ignore: %@"
+ "Rejecting XPC connection from pid %d! (Missing entitlement: '%@')! (API: ACCTransportClient / acc_transport_client)"
+ "[#Accessory Properties] Ignoring removal of read-only property %@"
+ "[#Accessory Properties] Ignoring set of read-only property %@"
+ "_CFArrayApplierFunction_handleCertList: certificate Type %@ is not in [0, %d), not eligible for auth"
+ "blePairing accessoryAttached: %@, blePairingUUID %@ accInfoDict=%@ supportedPairTypes=%@ createTimestampMS conn=%llu endpoint=%llu"
- "Unentitled XPC connection from pid %d! (Missing entitlement: '%@')! (API: ACCTransportClient / acc_transport_client)"
- "blePairing accessoryAttached: %@, blePairingUUID %@ accInfoDict=%@ supportedPairTypes=%@"
```
