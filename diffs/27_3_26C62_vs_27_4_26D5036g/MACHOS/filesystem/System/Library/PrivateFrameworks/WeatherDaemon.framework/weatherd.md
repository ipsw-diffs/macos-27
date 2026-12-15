## weatherd

> `/System/Library/PrivateFrameworks/WeatherDaemon.framework/weatherd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__oslogstring`
- `__TEXT.__swift5_typeref`
- `__TEXT.__swift5_entry`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_fieldmd`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_capture`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-1516.0.1.0.0
-  __TEXT.__text: 0x71a64
+1526.0.0.0.0
+  __TEXT.__text: 0x71b70
   __TEXT.__auth_stubs: 0x39d0
   __TEXT.__objc_stubs: 0xa00
   __TEXT.__objc_methlist: 0x518
-  __TEXT.__const: 0x2f20
+  __TEXT.__const: 0x2f30
   __TEXT.__cstring: 0x893
   __TEXT.__oslogstring: 0x4094
   __TEXT.__objc_classname: 0x871

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 2245
+  Functions: 2243
   Symbols:   1404
   CStrings:  598
 
CStrings:
+ "An error occurred while handling severe message: %{public}s %@"
+ "An error occurred while validating notification subscriptions: %{public}s %@"
+ "Failed to deliver debug notification for message: %{public}s with error: %{public}s %@"
+ "Failed to handle severe message %{public}s with error: %{public}s %@"
- "An error occurred while handling severe message: %{public}s"
- "An error occurred while validating notification subscriptions: %{public}s"
- "Failed to deliver debug notification for message: %{public}s with error: %{public}s"
- "Failed to handle severe message %{public}s with error: %{public}s"
```
