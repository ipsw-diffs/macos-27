## FedStatsPlugin

> `/System/Library/PrivateFrameworks/FedStatsPlugin.framework/Versions/A/FedStatsPlugin`

```diff

-54.0.0.0.0
-  __TEXT.__text: 0x31fcc
+56.0.0.0.0
+  __TEXT.__text: 0x37400
   __TEXT.__objc_methlist: 0x20
-  __TEXT.__const: 0xec8
-  __TEXT.__constg_swiftt: 0x668
-  __TEXT.__swift5_typeref: 0x65c
-  __TEXT.__swift5_fieldmd: 0x624
-  __TEXT.__swift5_types: 0x54
-  __TEXT.__swift5_reflstr: 0x8c2
-  __TEXT.__oslogstring: 0x191c
-  __TEXT.__cstring: 0xbf3
+  __TEXT.__const: 0xf48
+  __TEXT.__constg_swiftt: 0x6d8
+  __TEXT.__swift5_typeref: 0x766
+  __TEXT.__swift5_fieldmd: 0x62c
+  __TEXT.__swift5_types: 0x5c
+  __TEXT.__swift5_reflstr: 0x7f2
+  __TEXT.__oslogstring: 0x1abc
+  __TEXT.__cstring: 0xbd3
   __TEXT.__swift5_capture: 0xb4
-  __TEXT.__swift5_proto: 0x40
+  __TEXT.__swift5_proto: 0x48
   __TEXT.__swift5_protos: 0xc
   __TEXT.__swift5_builtin: 0x14
   __TEXT.__swift5_mpenum: 0x8

   __TEXT.__swift_as_ret: 0x20
   __TEXT.__swift_as_cont: 0x20
   __TEXT.__swift5_assocty: 0x18
-  __TEXT.__unwind_info: 0x910
-  __TEXT.__eh_frame: 0x12c8
+  __TEXT.__unwind_info: 0x968
+  __TEXT.__eh_frame: 0x12f8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_classlist: 0x80
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_selrefs: 0x120
-  __DATA_CONST.__got: 0x338
-  __AUTH_CONST.__const: 0xb90
-  __AUTH_CONST.__objc_const: 0xd80
-  __AUTH_CONST.__auth_got: 0x9f8
+  __DATA_CONST.__got: 0x340
+  __AUTH_CONST.__const: 0xcc0
+  __AUTH_CONST.__objc_const: 0xd40
+  __AUTH_CONST.__auth_got: 0xa00
   __AUTH.__objc_data: 0xf0
-  __AUTH.__data: 0xb90
-  __DATA.__data: 0x590
+  __AUTH.__data: 0xbb8
+  __DATA.__data: 0x5e8
   __DATA.__common: 0xe0
   __DATA.__bss: 0x600
   __DATA_DIRTY.__data: 0x208

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 526
-  Symbols:   432
-  CStrings:  200
+  Functions: 559
+  Symbols:   451
+  CStrings:  205
 
Symbols:
+ __DATA__TtC14FedStatsPlugin23DummyDonationParameters
+ __IVARS__TtC14FedStatsPlugin23DummyDonationParameters
+ __METACLASS_DATA__TtC14FedStatsPlugin23DummyDonationParameters
+ ___swift_memcpy25_8
+ ___swift_memcpy41_8
+ _log1p
+ _symbolic SDy_____SiG 15PriMLFoundation12CollectionIdV
+ _symbolic SaySDyS2SGG
+ _symbolic Say_____12collectionId_SDyS2SG12cohortValuestG 15PriMLFoundation12CollectionIdV
+ _symbolic SdSg
+ _symbolic _____ 14FedStatsPlugin17GammaDistributionV
+ _symbolic _____ 14FedStatsPlugin23DummyDonationParametersC
+ _symbolic _____ 14FedStatsPlugin28NegativeBinomialDistributionV
+ _symbolic _____12collectionId_SDyS2SG12cohortValuest 15PriMLFoundation12CollectionIdV
+ _symbolic _____Sg 14FedStatsPlugin23DummyDonationParametersC
+ _symbolic ______Sit 15PriMLFoundation12CollectionIdV
+ _symbolic _____ySDyS2SGG s11_SetStorageC
+ _symbolic _____ySDyS2SGG s23_ContiguousArrayStorageC
+ _symbolic _____y_____12collectionId_SDyS2SG12cohortValuestG s23_ContiguousArrayStorageC 15PriMLFoundation12CollectionIdV
+ _symbolic _____y_____G s11_SetStorageC 15PriMLFoundation12CollectionIdV
+ _symbolic _____y_____G s23_ContiguousArrayStorageC 15PriMLFoundation12CollectionIdV
+ _symbolic _____y_____SiG s18_DictionaryStorageC 15PriMLFoundation12CollectionIdV
+ _symbolic _____yypG s23_ContiguousArrayStorageC
+ _type_layout_string 14FedStatsPlugin17GammaDistributionV
+ _type_layout_string 14FedStatsPlugin28NegativeBinomialDistributionV
- __DATA__TtC14FedStatsPlugin25DefaultDonationParameters
- __IVARS__TtC14FedStatsPlugin25DefaultDonationParameters
- __METACLASS_DATA__TtC14FedStatsPlugin25DefaultDonationParameters
- _symbolic _____ 14FedStatsPlugin25DefaultDonationParametersC
- _symbolic _____Sg 14FedStatsPlugin25DefaultDonationParametersC
- _symbolic _____ySS_SStG s23_ContiguousArrayStorageC
CStrings:
+ "[%s] '%s' and '%s' must both be set, with r > 0 and 0 < q < 1"
+ "[%s] '%s' has repeated cohort %s"
+ "[%s] '%s' must be a non-empty array of dictionaries"
+ "[%s] Adding %ld dummy donation(s) to %s"
+ "[%s] Default data point not encodable, skipping donation for %s"
+ "[%s] Donating to %ld collection(s)"
+ "[%s] Dropping %ld data points in unlisted cohort %s"
+ "[%s] Dummy donation parameters aren't supported with a Morpheus encoder"
+ "[%s] Dummy donation parameters configured"
+ "[%s] Encoding %ld data points and %ld donation(s) for collection %s"
+ "[%s] Invalid distribution for r=%f, q=%f, P=%ld"
+ "[%s] Invalid expectedPopulationSize value %ld"
+ "[%s] No dummy donation parameters are set, continuing without dummy donations"
+ "[%s] cohortParameters row keys %s don't match the recipe's cohorts %s"
+ "[%s] r=%f, q=%f achieve delta=%f, above the stated delta=%f at epsilon=%f"
+ "[%s] r=%f, q=%f are too large to verify on device"
+ "[%s] r=%f, q=%f expect %f dummies per cohort, above %f"
+ "cohortParameters"
+ "dummyDonationParameters"
+ "expectedPopulationSize"
- "Invalid row count for row %s, with first row count %s"
- "No expected cohort size for cohorts %s"
- "No expected cohort size value for cohorts %s"
- "Privacy parameter `expectedCohortSizes` has repeated values for %s"
- "[%s] Adding %ld default values = %s"
- "[%s] Default donation parameters configured"
- "[%s] Encoding %ld data points for collection %s"
- "[%s] Invalid defaultExpectedCohortSize value %ld"
- "[%s] Missing expectedCohortSize for %s"
- "[%s] No default donation parameters are set, continuing without injecting default values"
- "[%s] This should never happen, no field values for %s"
- "defaultDonationParameters"
- "defaultExpectedCohortSize"
- "expectedCohortSize"
- "expectedCohortSizes"
```
