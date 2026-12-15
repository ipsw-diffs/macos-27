## AE

> `/System/Library/Frameworks/CoreServices.framework/Versions/A/Frameworks/AE.framework/Versions/A/AE`

```diff

-995.2.1.0.0
-  __TEXT.__text: 0x61ac0
-  __TEXT.__const: 0xae4
+995.3.1.0.0
+  __TEXT.__text: 0x62668
+  __TEXT.__const: 0xaec
   __TEXT.__cstring: 0x317c
-  __TEXT.__oslogstring: 0x9bf3
+  __TEXT.__oslogstring: 0x9c86
   __TEXT.__dof_AE_DTRACE: 0x643
   __TEXT.__unwind_info: 0x1510
   __TEXT.__eh_frame: 0x50

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libc++.1.dylib
-  Functions: 1356
+  Functions: 1357
   Symbols:   813
-  CStrings:  1062
+  CStrings:  1063
 
CStrings:
+ "%{public}*cDenying kAEStartRecording because the event or event sender is not permitted, %{private}s"
+ "%{public}*caeProcessIncomingEvent: Discarding a recording event of type %c%c%c%c/%c%c%c%c returnID=%d because it was not consumed by a recorder handler"
- "%{public}*cDenying kAENotifyStartRecording bacause the event or event sender is not permitted, %{public}s"
```
