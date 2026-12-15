## WeatherUI

> `/System/iOSSupport/System/Library/PrivateFrameworks/WeatherUI.framework/Versions/A/WeatherUI`

### Sections with Same Size but Changed Content

- `__TEXT.__oslogstring`

```diff

-1516.0.1.0.0
-  __TEXT.__text: 0x511b50
+1526.0.0.0.0
+  __TEXT.__text: 0x5130fc
   __TEXT.__objc_methlist: 0x34cc
   __TEXT.__const: 0x545b4
-  __TEXT.__cstring: 0x201c3
+  __TEXT.__cstring: 0x20563
   __TEXT.__gcc_except_tab: 0x494
   __TEXT.__oslogstring: 0x26b7
   __TEXT.__ustring: 0xd2
   __TEXT.__constg_swiftt: 0xa614
-  __TEXT.__swift5_typeref: 0x1fc50
-  __TEXT.__swift5_reflstr: 0xa8d3
-  __TEXT.__swift5_fieldmd: 0xcb78
+  __TEXT.__swift5_typeref: 0x1fc48
+  __TEXT.__swift5_reflstr: 0xa8f3
+  __TEXT.__swift5_fieldmd: 0xcb90
   __TEXT.__swift5_builtin: 0x1cc
   __TEXT.__swift5_assocty: 0x1f88
   __TEXT.__swift5_proto: 0x18b8

   __TEXT.__swift_as_entry: 0x10
   __TEXT.__swift_as_ret: 0x14
   __TEXT.__swift_as_cont: 0x24
-  __TEXT.__unwind_info: 0xe188
+  __TEXT.__unwind_info: 0xe1c8
   __TEXT.__eh_frame: 0x5648
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __AUTH_CONST.__cfstring: 0xe20
   __AUTH_CONST.__objc_const: 0x9828
   __AUTH_CONST.__objc_intobj: 0x78
-  __AUTH_CONST.__auth_got: 0x3e80
+  __AUTH_CONST.__auth_got: 0x3e98
   __AUTH.__objc_data: 0x288
   __AUTH.__data: 0x4dc0
   __DATA.__objc_ivar: 0x394
-  __DATA.__data: 0x6fe0
+  __DATA.__data: 0x7000
   __DATA.__bss: 0x1d348
   __DATA.__common: 0x2a0
   __DATA_DIRTY.__objc_data: 0x1618

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 21358
+  Functions: 21392
   Symbols:   8693
-  CStrings:  2319
+  CStrings:  2328
 
Symbols:
+ _swift_getErrorValue
- _symbolic ______p s5ErrorP
CStrings:
+ "A chance of precipitation below the argument, shown beside a weather icon or before a countdown such as \"in 2h\". \"<\" means \"less than\" and may be replaced by your language's equivalent symbol, word or order. Space is limited. The argument is a formatted percentage, ex: \"5%\""
+ "Accessibility description of a day's chance of rain showers in the daily forecast, when it is below the argument. The argument is a formatted percentage, ex: \"5%\""
+ "Accessibility description of a day's chance of snow showers in the daily forecast, when it is below the argument. The argument is a formatted percentage, ex: \"5%\""
+ "Error decoding the disk backed weather attribution data. Error=%{public}s %@"
+ "Error while updating attribution. Error=%{public}s %@"
+ "Failed to fetch weather for the location. location=%{private,mask.hash}s, error=%{public}s %@"
+ "Sunrise/sunset day has no daylightStart/daylightEnd. sunrise=%{private}s sunset=%{private}s"
+ "SunriseSunsetViewModelFactory: next sun event is %{private}s. Calculated from location: %{private,mask.hash}s(%{private,mask.hash}f, %{private,mask.hash}f), current time:%{public}s, timeZone:%{public}s"
+ "conditionIconProvider"
+ "daily_forecast_precipitation_chance_less_than_rain_accessibility"
+ "daily_forecast_precipitation_chance_less_than_snow_accessibility"
+ "less than %@ chance of rain"
+ "less than %@ chance of snow"
+ "precipitation_chance_less_than"
- "Error decoding the disk backed weather attribution data. Error=%{public}@"
- "Error while updating attribution. Error=%{public}@"
- "Failed to fetch weather for the location. location=%{private,mask.hash}s, error=%{public}s"
- "Sunrise/sunset day has no daylightStart/daylightEnd. sunrise=%{public}s sunset=%{public}s"
- "SunriseSunsetViewModelFactory: next sun event is %{public}s. Calculated from location: %{private,mask.hash}s(%{private,mask.hash}f, %{private,mask.hash}f), current time:%{public}s, timeZone:%{public}s"
```
