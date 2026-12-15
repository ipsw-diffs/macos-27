## HIServices

> `/System/Library/Frameworks/ApplicationServices.framework/Versions/A/Frameworks/HIServices.framework/Versions/A/HIServices`

```diff

-835.12.0.0.0
-  __TEXT.__text: 0x61610
+836.1.0.0.0
+  __TEXT.__text: 0x61cb0
   __TEXT.__objc_methlist: 0x10c
   __TEXT.__const: 0x16f0
-  __TEXT.__cstring: 0x6d38
-  __TEXT.__oslogstring: 0x29ff
+  __TEXT.__cstring: 0x6e00
+  __TEXT.__oslogstring: 0x2c12
   __TEXT.__dlopen_cstrs: 0x184
   __TEXT.__ustring: 0xd2
   __TEXT.__gcc_except_tab: 0x344
   __TEXT.__dof_Accessibi: 0x90c
-  __TEXT.__unwind_info: 0x1ed8
+  __TEXT.__unwind_info: 0x1eb8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x1998
+  __DATA_CONST.__const: 0x1a18
   __DATA_CONST.__objc_classlist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_selrefs: 0x220

   __DATA.__objc_ivar: 0x1c
   __DATA.__data: 0x20f8
   __DATA.__crash_info: 0x148
-  __DATA.__bss: 0x5c48
+  __DATA.__bss: 0x5ca8
   __DATA.__common: 0x44
   __DATA_DIRTY.__objc_data: 0xa0
   __DATA_DIRTY.__data: 0x114

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 2067
-  Symbols:   3388
-  CStrings:  1463
+  Functions: 2059
+  Symbols:   3393
+  CStrings:  1481
 
Symbols:
+ _CoreDragGestureChanged.sLastIgnoredDragRef
+ _EndTrackingInApplication
+ _RejectUnexpectedMessage.sNextRepeat
+ _RejectUnexpectedMessage.sRepeats
+ _StringFromFlags
+ _StringFromFlags.flagsString
+ _StringFromFlags.flagsString$tlv$init
+ _StringFromTrackingOptions.trackingOptionNames
+ ___CoreDragStartDraggingAsync_block_invoke
- _OUTLINED_FUNCTION_24
- _OUTLINED_FUNCTION_25
- _StringFromDragInfo.flagsString
- _StringFromDragInfo.flagsString$tlv$init
CStrings:
+ "%llx CoreDragTerminate - terminate receiver %d."
+ "%llx Did end dragging: %s"
+ "%llx Dispose drag reference. Source pid %d."
+ "%llx Drop destination %d is unresponsive. Ending drag."
+ "%llx Dropped on %d: %{public}s"
+ "%llx Entered process %d"
+ "%llx Exited process %d"
+ "%llx Ignoring gesture changed. loop info is NULL. The loop never began or has ended. Gesture %d, drag state %{public}s, flags %{public}s."
+ "%llx Ignoring kDragIPCEnterApplication for drag %llx from pid %d: still holding drag %llx from pid %d."
+ "%llx Ignoring unexpected %{public}s: %{public}s. Sender pid %d, expected pid %d, occurrence %u."
+ "%llx Receiving drag from pid %d."
+ "%llx Request cancel drag."
+ "%llx Started drag at: %.1f, %.1f, options: %{public}s"
+ "%llx Still waiting %.0f s for pid %d to finish the drop."
+ "%llx Will end dragging: %s"
+ "--"
+ "MouseButtonIsDown"
+ "canceled"
+ "drag not accepted"
+ "kCoreDragAsyncDragging"
+ "kCoreDragScaleImage"
+ "kCoreDragShowDragWindowImmediately"
+ "kCoreDragStartAtSignificantMovement"
+ "kCoreDragTrackRegionAndImage"
+ "kCoreDragUseGesture"
+ "success"
- "%llx CoreDragCancelDrag"
- "%llx CoreDragTerminate - terminate receiver"
- "%llx Dispose drag reference."
- "%llx Drop destination is unresponsive. Ending drag."
- "%llx Dropped on connection %u: %s"
- "%llx End dragging: %s"
- "%llx Ignoring unexpected %{public}s: %{public}s."
- "kMouseButtonIsDown"
```
