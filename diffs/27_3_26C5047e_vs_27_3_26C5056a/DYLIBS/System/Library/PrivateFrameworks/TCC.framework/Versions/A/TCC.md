## TCC

> `/System/Library/PrivateFrameworks/TCC.framework/Versions/A/TCC`

```diff

-925.0.13.3.2
-  __TEXT.__text: 0x20900
+925.3.4.0.0
+  __TEXT.__text: 0x2107c
   __TEXT.__objc_methlist: 0x11c
   __TEXT.__const: 0x3c0
-  __TEXT.__cstring: 0x3e30
-  __TEXT.__oslogstring: 0x269a
-  __TEXT.__unwind_info: 0xb78
+  __TEXT.__cstring: 0x3f1b
+  __TEXT.__oslogstring: 0x277f
+  __TEXT.__unwind_info: 0xba0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0xa78
+  __DATA_CONST.__const: 0xad8
   __DATA_CONST.__objc_classlist: 0x70
   __DATA_CONST.__objc_protolist: 0x78
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_selrefs: 0xa8
   __DATA_CONST.__objc_superrefs: 0x8
   __DATA_CONST.__got: 0x0
-  __AUTH_CONST.__const: 0x21b8
-  __AUTH_CONST.__cfstring: 0x1880
+  __AUTH_CONST.__const: 0x21d8
+  __AUTH_CONST.__cfstring: 0x18a0
   __AUTH_CONST.__objc_const: 0xf58
   __AUTH_CONST.__auth_got: 0x0
   __AUTH.__objc_data: 0x190
   __AUTH.__data: 0x208
-  __DATA.__data: 0x950
-  __DATA.__bss: 0xa8
+  __DATA.__data: 0x958
+  __DATA.__bss: 0xc8
   __DATA_DIRTY.__objc_data: 0x2d0
   __DATA_DIRTY.__bss: 0xb8
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 815
-  Symbols:   1096
-  CStrings:  770
+  Functions: 826
+  Symbols:   1109
+  CStrings:  779
 
Symbols:
+ _CFDictionaryApplyFunction
+ ____tcc_server_live_activity_queue_block_invoke
+ ___tcc_authorization_notify_live_activity_of_access_block_invoke
+ __tcc_live_activity_find_oldest
+ __tcc_server_live_activity_queue.live_activity_queue
+ __tcc_server_live_activity_queue.live_activity_queue_once
+ _clock_gettime_nsec_np
+ _kTCCAccessCheckOptionNotifyLiveActivity
+ _live_activity_lock
+ _live_activity_reported_at
+ _tcc_authorization_notify_live_activity_of_access
+ _tcc_message_options_get_notify_live_activity
+ _tcc_message_options_set_notify_live_activity
CStrings:
+ "%{public}s: %{public}@ for subject pid %d"
+ "%{public}s: %{public}@ for subject pid %d, target pid %d"
+ "%{public}s: the indirect object for %{public}@ is not a target app named by an audit token"
+ "%{public}s: unknown service %{public}@"
+ "TCCD_MSG_MESSAGE_OPTION_NOTIFY_LIVE_ACTIVITY_KEY"
+ "com.apple.TCC.notify_live_activity"
+ "kTCCAccessCheckOptionNotifyLiveActivity"
+ "tcc_authorization_notify_live_activity_of_access"
+ "tcc_authorization_notify_live_activity_of_access_block_invoke"
```
