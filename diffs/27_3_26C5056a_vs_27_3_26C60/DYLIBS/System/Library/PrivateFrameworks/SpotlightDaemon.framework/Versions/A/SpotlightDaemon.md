## SpotlightDaemon

> `/System/Library/PrivateFrameworks/SpotlightDaemon.framework/Versions/A/SpotlightDaemon`

```diff

 2465.2.13.400.0
-  __TEXT.__text: 0xcc498
-  __TEXT.__objc_methlist: 0x4e5c
+  __TEXT.__text: 0xcc9dc
+  __TEXT.__objc_methlist: 0x4e7c
   __TEXT.__const: 0x430
-  __TEXT.__cstring: 0x9ed9
+  __TEXT.__cstring: 0x9eb6
   __TEXT.__gcc_except_tab: 0x4714
-  __TEXT.__oslogstring: 0xc578
-  __TEXT.__unwind_info: 0x35b0
+  __TEXT.__oslogstring: 0xc633
+  __TEXT.__unwind_info: 0x35c0
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_protolist: 0x50
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3e60
+  __DATA_CONST.__objc_selrefs: 0x3e78
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x158
   __DATA_CONST.__objc_arraydata: 0x2f0
   __DATA_CONST.__got: 0xbf8
   __AUTH_CONST.__const: 0x59e8
-  __AUTH_CONST.__cfstring: 0x81a0
-  __AUTH_CONST.__objc_const: 0x6680
+  __AUTH_CONST.__cfstring: 0x8140
+  __AUTH_CONST.__objc_const: 0x66d0
   __AUTH_CONST.__weak_auth_got: 0x10
   __AUTH_CONST.__objc_arrayobj: 0x360
   __AUTH_CONST.__objc_intobj: 0x210
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__auth_got: 0x10a0
   __AUTH.__objc_data: 0x320
-  __DATA.__objc_ivar: 0x56c
+  __DATA.__objc_ivar: 0x574
   __DATA.__data: 0x3f0
   __DATA.__bss: 0x208
   __DATA.__common: 0x4

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libutil.dylib
-  Functions: 3519
-  Symbols:   6886
-  CStrings:  2658
+  Functions: 3524
+  Symbols:   6896
+  CStrings:  2662
 
Symbols:
+ -[SDConnectionConfiguration mayUseSupplementalQueryFields]
+ -[SDConnectionConfiguration platformBinary]
+ -[SDConnectionConfiguration shouldLogSupplementalQueryFieldRejection]
+ -[SPCoreSpotlightTask _makeAdditionalQueryGroupsForQueryContext:]
+ -[SPCoreSpotlightTask _makeInstantAnswersQueryGroupsForQueryContext:]
+ GCC_except_table51
+ GCC_except_table55
+ GCC_except_table57
+ GCC_except_table62
+ GCC_except_table65
+ GCC_except_table68
+ GCC_except_table76
+ GCC_except_table79
+ GCC_except_table83
+ _OBJC_IVAR_$_SDConnectionConfiguration._platformBinary
+ _OBJC_IVAR_$_SDConnectionConfiguration._supplementalQueryFieldRejectionLogged
+ _bundleIDsOutsideScope
+ _objc_msgSend$_makeAdditionalQueryGroupsForQueryContext:
+ _objc_msgSend$_makeInstantAnswersQueryGroupsForQueryContext:
+ _objc_msgSend$initWithXPCDictionary:decodeOptions:
+ _objc_msgSend$mayUseSupplementalQueryFields
+ _objc_msgSend$platformBinary
+ _objc_msgSend$shouldLogSupplementalQueryFieldRejection
- -[SPCoreSpotlightTask _makeAdditionalQueryStringForQueryContext:]
- -[SPCoreSpotlightTask _makeInstantAnswersQueryStringForQueryContext:]
- GCC_except_table50
- GCC_except_table54
- GCC_except_table56
- GCC_except_table61
- GCC_except_table64
- GCC_except_table66
- GCC_except_table74
- GCC_except_table78
- _objc_msgSend$_makeAdditionalQueryStringForQueryContext:
- _objc_msgSend$_makeInstantAnswersQueryStringForQueryContext:
- _objc_msgSend$initWithXPCDictionary:
CStrings:
+ "Client %@ sent a query without a context dictionary"
+ "Ignoring search allowed-bundleIDs/allow-mail entitlements from %s client %@ (pid %d)"
+ "Ignoring supplemental query fields from client %@"
+ "abi"
+ "aq"
+ "iab"
+ "iaq"
- "((%@) && (%@ == \"%@\") && (%@))"
- "((%@) && (%@))"
- "25F"
```
