## com.apple.iokit.IO80211Family

> `com.apple.iokit.IO80211Family`

```diff

 1590.5.0.0.0
   __TEXT.__os_log: 0x9e90
   __TEXT.__const: 0x2bec0
-  __TEXT.__cstring: 0x99a2c
-  __TEXT_EXEC.__text: 0x272248
+  __TEXT.__cstring: 0x99c56
+  __TEXT_EXEC.__text: 0x272630
   __TEXT_EXEC.__auth_stubs: 0x1430
   __DATA.__data: 0x5ee0
   __DATA.__common: 0x50d0

   __DATA_CONST.__auth_got: 0xa18
   __DATA_CONST.__got: 0x150
   __DATA_CONST.__auth_ptr: 0x20
-  Functions: 13172
-  Symbols:   17187
-  CStrings:  14948
+  Functions: 13173
+  Symbols:   17188
+  CStrings:  14956
 
Symbols:
+ _expandNANAvailabilityTimeBitmap
Functions:
~ __Z27IO80211_io80211isDebuggablev : 228 -> 292
~ __ZN17IO80211Controller19io80211isDebuggableEPb : 240 -> 300
+ _expandNANAvailabilityTimeBitmap
~ __ZN30IO80211NANRadioResourceManager32saveCurrentCommitedRawTimebitmapEP37apple80211_nan_committed_availabilityP38apple80211_nan_committed_base_schedule : 900 -> 740
~ __ZN27IO80211NANServiceDescriptor17parseSDAAttributeEP24apple80211_nan_attributetP18apple80211_sdf_ctx : 1528 -> 1596
~ __ZN27IO80211NANServiceDescriptor25parseSDExtensionAttributeEP24apple80211_nan_attributetP18apple80211_sdf_ctx : 608 -> 1052
~ __ZN23IO80211VirtualInterface11bpfTapInputEP6__mbufjPvm : 548 -> 820
+ __ZN23IO80211VirtualInterface8logDebugEyPKcz
- __ZN23IO80211VirtualInterface8logDebugEyPKcz
CStrings:
+ "%s: ERROR: Parsing SD Extension Attribute, invalid service info length %u, remaining %d\n"
+ "%s: ERROR: Parsing SD Extension Attribute, service info length %u exceeds %u\n"
+ "%s: ERROR: memory allocation failed for ext service info, len %u\n"
+ "%s: ERROR: memory allocation failed for service info, len %u\n"
+ "%s::%s dropping oversized mbuf chain (aflen %zu + mbuf_len %zu exceeds capacity %zu)\n"
+ "ERROR: %s: Parsing SD Extension Attr, length %u too short\n"
+ "ERROR: %s: Parsing SD Extension Attr, length %u too short for range limit\n"
+ "ERROR: %s: Parsing SD Extension Attr, length %u too short for service info length\n"
+ "ERROR: %s: Parsing SD Extension Attr, length %u too short for service update indicator\n"
+ "Nov 14 2026 16:36:31"
+ "bpfTapInput"
- "%s: ERROR: Parsing SD Extension Attribute, invalid service info length, %d, %d\n"
- "ERROR: %s: Parsing SD Extension Attr, expected length %d vs %d\n"
- "Nov 17 2026 18:46:05"
```
