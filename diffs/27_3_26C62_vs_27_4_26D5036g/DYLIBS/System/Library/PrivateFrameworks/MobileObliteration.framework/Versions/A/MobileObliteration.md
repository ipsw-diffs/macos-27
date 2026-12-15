## MobileObliteration

> `/System/Library/PrivateFrameworks/MobileObliteration.framework/Versions/A/MobileObliteration`

```diff

-402.60.6.0.0
-  __TEXT.__text: 0xed8
+402.80.2.0.0
+  __TEXT.__text: 0x1658
   __TEXT.__objc_methlist: 0x19c
-  __TEXT.__cstring: 0x38d
+  __TEXT.__cstring: 0x5cb
   __TEXT.__const: 0x50
   __TEXT.__gcc_except_tab: 0x34
   __TEXT.__oslogstring: 0xfb
-  __TEXT.__unwind_info: 0xe8
+  __TEXT.__unwind_info: 0xf8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x138
+  __DATA_CONST.__const: 0x168
   __DATA_CONST.__objc_classlist: 0x8
   __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x158
+  __DATA_CONST.__objc_selrefs: 0x1f0
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x8
+  __DATA_CONST.__objc_arraydata: 0x48
   __DATA_CONST.__got: 0x0
   __AUTH_CONST.__const: 0x60
-  __AUTH_CONST.__cfstring: 0x480
+  __AUTH_CONST.__cfstring: 0x6e0
   __AUTH_CONST.__objc_const: 0x1d0
+  __AUTH_CONST.__objc_arrayobj: 0x18
+  __AUTH_CONST.__objc_intobj: 0x48
   __AUTH_CONST.__auth_got: 0x0
   __DATA.__objc_ivar: 0x4
   __DATA.__data: 0xc0

   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 29
-  Symbols:   159
-  CStrings:  42
+  Functions: 32
+  Symbols:   203
+  CStrings:  64
 
Symbols:
+ _CFDataGetTypeID
+ _CFGetTypeID
+ _CFStringGetTypeID
+ _IOObjectRelease
+ _IORegistryEntrySearchCFProperty
+ _IOServiceGetMatchingService
+ _IOServiceMatching
+ _Mobile_Obliterate_CopyStatistics
+ _OBJC_CLASS_$_NSCharacterSet
+ _OBJC_CLASS_$_NSConstantArray
+ _OBJC_CLASS_$_NSConstantIntegerNumber
+ _OBJC_CLASS_$_NSMutableArray
+ _OBJC_CLASS_$_NSMutableDictionary
+ _OBJC_CLASS_$_NSNumber
+ _OBJC_CLASS_$_NSRegularExpression
+ _OBJC_CLASS_$_NSString
+ _kObliterationStatisticsEndTimestampKey
+ _kObliterationStatisticsErrorKey
+ _kObliterationStatisticsFailureCodesKey
+ _kObliterationStatisticsSanitizeStatusKey
+ _kObliterationStatisticsStartTimestampKey
+ _kObliterationStatisticsTypeKey
+ _match_group
+ _objc_msgSend$addObject:
+ _objc_msgSend$arrayWithCapacity:
+ _objc_msgSend$controlCharacterSet
+ _objc_msgSend$copy
+ _objc_msgSend$dictionaryWithCapacity:
+ _objc_msgSend$firstMatchInString:options:range:
+ _objc_msgSend$indexOfObject:
+ _objc_msgSend$initWithData:encoding:
+ _objc_msgSend$isEqualToString:
+ _objc_msgSend$length
+ _objc_msgSend$longLongValue
+ _objc_msgSend$numberWithLongLong:
+ _objc_msgSend$numberWithUnsignedChar:
+ _objc_msgSend$numberWithUnsignedInteger:
+ _objc_msgSend$rangeAtIndex:
+ _objc_msgSend$regularExpressionWithPattern:options:error:
+ _objc_msgSend$setObject:forKeyedSubscript:
+ _objc_msgSend$stringByTrimmingCharactersInSet:
+ _objc_msgSend$substringWithRange:
+ _obliteration_type_from_name
+ _strtoull
CStrings:
+ "BrickOnly"
+ "EACS"
+ "EndTimestamp"
+ "EpDM"
+ "FailureCodes"
+ "IODTNVRAM"
+ "IOService"
+ "MarkerCreate"
+ "RRTS"
+ "SanitizeStatus"
+ "StartTimestamp"
+ "WipeAndBrick"
+ "^([A-Za-z]+) [Dd]one @([0-9]{1,18}), start=([0-9]{1,18}), Err:(-?[0-9]{1,18}), By:.*, sanitize=(none|success|failed) \\[gF: 0x([0-9A-Fa-f]{16})\\]$"
+ "^([A-Za-z]+) [Dd]one @([0-9]{1,18}), start=([0-9]{1,18}), sanitize=(none|success|failed), Caller: .*, Reason: .* \\[gF: 0x([0-9A-Fa-f]{16})\\]$"
+ "^EACS @([0-9]{1,18}), start=([0-9]{1,18}), sanitize=(none|success|failed), err=0x([0-9A-Fa-f]{1,16})$"
+ "failed"
+ "i"
+ "obliteration"
+ "safeEACS"
+ "safeEpDM"
+ "safeRRTS"
+ "success"
```
