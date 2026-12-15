## EmbeddedAcousticRecognition

> `/System/Library/PrivateFrameworks/EmbeddedAcousticRecognition.framework/Versions/A/EmbeddedAcousticRecognition`

```diff

-3610.7.2.0.0
-  __TEXT.__text: 0xadfac8
+3615.5.1.0.0
+  __TEXT.__text: 0xadfd48
   __TEXT.__objc_methlist: 0x6bbc
-  __TEXT.__const: 0x5ed38
-  __TEXT.__gcc_except_tab: 0xc0968
-  __TEXT.__cstring: 0x7a2e7
+  __TEXT.__const: 0x5ed28
+  __TEXT.__gcc_except_tab: 0xc09a0
+  __TEXT.__cstring: 0x7a1d7
   __TEXT.__oslogstring: 0x3231
   __TEXT.__ustring: 0xa8
   __TEXT.__dlopen_cstrs: 0x60

   __TEXT.__swift_as_ret: 0x1c
   __TEXT.__swift_as_cont: 0x28
   __TEXT.__swift5_capture: 0x114
-  __TEXT.__unwind_info: 0x3e9c0
+  __TEXT.__unwind_info: 0x3e9c8
   __TEXT.__eh_frame: 0x520
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 40086
-  Symbols:   61120
-  CStrings:  19860
+  Functions: 40087
+  Symbols:   61123
+  CStrings:  19866
 
Symbols:
+ GCC_except_table1658
+ GCC_except_table1660
+ GCC_except_table1665
+ GCC_except_table1670
+ GCC_except_table1684
+ GCC_except_table1695
+ __ZNK5kaldi6quasar31OnlineLatticeBiglmFasterDecoderIN3fst3FstINS2_6ArcTplINS2_17TropicalWeightTplIfEEiEEEENS2_29CacheDeterministicOnDemandFstIS7_NS2_24DeterministicOnDemandFstIS7_EEEEE17PartialTraceback2ERNSt3__16vectorIiNSE_9allocatorIiEEEERiRKNS_16WordBoundaryInfoEbPb
+ __ZNK5kaldi6quasar31OnlineLatticeBiglmFasterDecoderIN3fst3FstINS2_6ArcTplINS2_17TropicalWeightTplIfEEiEEEENS2_29CacheDeterministicOnDemandFstIS7_NS2_24DeterministicOnDemandFstIS7_EEEEE32GetBestTokenForPartialTraceback2EbPb
- GCC_except_table1612
- GCC_except_table1653
- GCC_except_table1657
- GCC_except_table1697
- __ZNK5kaldi6quasar31OnlineLatticeBiglmFasterDecoderIN3fst3FstINS2_6ArcTplINS2_17TropicalWeightTplIfEEiEEEENS2_29CacheDeterministicOnDemandFstIS7_NS2_24DeterministicOnDemandFstIS7_EEEEE17PartialTraceback2ERNSt3__16vectorIiNSE_9allocatorIiEEEERiRKNS_16WordBoundaryInfoE
CStrings:
+ " finalInactiveExtraStablePartials="
+ " requireFinalActive="
+ "/^sdk/usr/local/include/boost/property_tree/detail/ptree_implementation.hpp"
+ "/^sdk/usr/local/include/boost/property_tree/detail/xml_parser_read_rapidxml.hpp"
+ "/^sdk/usr/local/include/boost/property_tree/json_parser.hpp"
+ "/^sdk/usr/local/include/boost/property_tree/json_parser/detail/parser.hpp"
+ "/^sdk/usr/local/include/boost/property_tree/json_parser/detail/write.hpp"
+ "/^sdk/usr/local/include/boost/uuid/detail/random_provider_posix.ipp"
+ "If true, only finalActive=true results can trigger eager results. finalActive=false may occur when the speaker is in the middle of a word or LME entity or if the speech partially matches the LME entity. If the speaker stops speaking right at that point, finalActive can be stuck as false forever. Setting this to false ensures an eager result is eventually triggered even if finalActive is stuck as false."
+ "Ignored if <= 0: The threshold for stable partial results is increased by this amount when finalActive=false and requireFinalActive=false. The increased threshold acts like a timeout by giving the speaker a little more time to finish speaking without waiting forever."
+ "final-inactive-extra-stable-partials"
+ "require-final-active"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/usr/local/include/boost/property_tree/detail/ptree_implementation.hpp"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/usr/local/include/boost/property_tree/detail/xml_parser_read_rapidxml.hpp"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/usr/local/include/boost/property_tree/json_parser.hpp"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/usr/local/include/boost/property_tree/json_parser/detail/parser.hpp"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/usr/local/include/boost/property_tree/json_parser/detail/write.hpp"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/usr/local/include/boost/uuid/detail/random_provider_posix.ipp"
```
