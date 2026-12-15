## WeatherCore

> `/System/Library/PrivateFrameworks/WeatherCore.framework/Versions/A/WeatherCore`

```diff

-1516.0.1.0.0
-  __TEXT.__text: 0x2a2358
+1526.0.0.0.0
+  __TEXT.__text: 0x2a2940
   __TEXT.__objc_methlist: 0x1450
-  __TEXT.__const: 0x249d8
-  __TEXT.__cstring: 0xd55a
-  __TEXT.__oslogstring: 0xf507
+  __TEXT.__const: 0x249f8
+  __TEXT.__cstring: 0xd59a
+  __TEXT.__oslogstring: 0xf547
   __TEXT.__swift5_typeref: 0x983a
-  __TEXT.__swift5_fieldmd: 0x8358
+  __TEXT.__swift5_fieldmd: 0x8388
   __TEXT.__constg_swiftt: 0x7720
   __TEXT.__swift5_builtin: 0xb4
-  __TEXT.__swift5_reflstr: 0x80e1
+  __TEXT.__swift5_reflstr: 0x8121
   __TEXT.__swift5_assocty: 0x1560
   __TEXT.__swift5_protos: 0x1ac
   __TEXT.__swift5_proto: 0x1d20

   __TEXT.__swift_as_ret: 0x744
   __TEXT.__swift_as_cont: 0x8ec
   __TEXT.__swift5_mpenum: 0x38
-  __TEXT.__unwind_info: 0xe958
-  __TEXT.__eh_frame: 0x1387c
+  __TEXT.__unwind_info: 0xe960
+  __TEXT.__eh_frame: 0x13884
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_superrefs: 0x30
   __DATA_CONST.__objc_arraydata: 0x10
   __DATA_CONST.__got: 0x12c0
-  __AUTH_CONST.__const: 0x17330
+  __AUTH_CONST.__const: 0x17368
   __AUTH_CONST.__cfstring: 0x3a0
   __AUTH_CONST.__objc_const: 0xa590
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH_CONST.__objc_intobj: 0x18
-  __AUTH_CONST.__auth_got: 0x2bb8
+  __AUTH_CONST.__auth_got: 0x2bb0
   __AUTH.__objc_data: 0x270
   __AUTH.__data: 0x12a0
   __DATA.__objc_ivar: 0x44

   __DATA.__bss: 0x1ec30
   __DATA.__common: 0x2c0
   __DATA_DIRTY.__objc_data: 0xd28
-  __DATA_DIRTY.__data: 0xacf8
+  __DATA_DIRTY.__data: 0xad08
   __DATA_DIRTY.__bss: 0x17840
   __DATA_DIRTY.__common: 0x110
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 19389
+  Functions: 19392
   Symbols:   5012
-  CStrings:  2040
+  CStrings:  2042
 
CStrings:
+ "Comparing distance between locations, location1=%{private,mask.hash}s, location2=%{private,mask.hash}s, distanceBetweenLocations=%{private,mask.hash}fm, locationEquivalenceDistance=%fm"
+ "Could not fetch available data sets; allowing the subscription change. Error=%{public}s %@"
+ "Failed to reverse geocode location. locationID=%{private,mask.hash}s, error=%{public}s %@"
+ "Failed to reverse geocode searchQuery. searchQuery=%{sensitive,mask.hash}s, error=%{public}s %@"
+ "Failed to reverse-geocode location, do not retry for weatherd. error=%{public}s %@"
+ "Failed to reverse-geocode location, retrying after delay=%{public}f, location=%{private,mask.hash}@, error=%{public}s %@"
+ "Locations are not equivalent, location1=%{private,mask.hash}s, location2=%{private,mask.hash}s, distanceBetweenLocations=%{private,mask.hash}fm, locationEquivalenceDistance=%fm"
+ "Reconciled the full location list. report=%{private}s"
+ "WeatherKit-based reverse geocode failed, falling back to GeoServices. locationID=%{private,mask.hash}s, error=%{public}s %@"
+ "isRainInYourAreaEnabled"
+ "isScatteredConditionsEnabled"
+ "weather.features.rainInYourArea.simulateEnabledThroughRemoteConfiguration"
+ "weather.features.scatteredConditions.simulateEnabledThroughRemoteConfiguration"
- "Comparing distance between locations, location1=%{private,mask.hash}s, location2=%{private,mask.hash}s, distanceBetweenLocations=%fm, locationEquivalenceDistance=%fm"
- "Could not fetch available data sets; allowing the subscription change. Error=%{public}s"
- "Failed to reverse geocode location. locationID=%{private,mask.hash}s, error=%{public}s"
- "Failed to reverse geocode searchQuery. searchQuery=%{sensitive,mask.hash}s, error=%{public}s"
- "Failed to reverse-geocode location, do not retry for weatherd. error=%{public}s"
- "Failed to reverse-geocode location, retrying after delay=%{public}f, location=%{private,mask.hash}@, error=%{public}s"
- "Locations are not equivalent, location1=%{private,mask.hash}s, location2=%{private,mask.hash}s, distanceBetweenLocations=%fm, locationEquivalenceDistance=%fm"
- "Reconciled the full location list. report=%{public}s"
- "WeatherKit-based reverse geocode failed, falling back to GeoServices. locationID=%{private,mask.hash}s, error=%{public}s"
- "weather.features.scatteredPrecipitation.simulateEnabledThroughRemoteConfiguration"
- "weather.location.showElevatedScatteredPrecipitation"
```
