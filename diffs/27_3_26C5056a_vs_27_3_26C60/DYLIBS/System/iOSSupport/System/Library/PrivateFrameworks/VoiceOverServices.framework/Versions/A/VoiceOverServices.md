## VoiceOverServices

> `/System/iOSSupport/System/Library/PrivateFrameworks/VoiceOverServices.framework/Versions/A/VoiceOverServices`

```diff

-3245.8.23.0.0
-  __TEXT.__text: 0x272d0
+3245.8.26.0.0
+  __TEXT.__text: 0x27840
   __TEXT.__objc_methlist: 0x29ec
   __TEXT.__dlopen_cstrs: 0x41
   __TEXT.__const: 0x50
   __TEXT.__gcc_except_tab: 0xc4
   __TEXT.__cstring: 0x648c
-  __TEXT.__oslogstring: 0x452
+  __TEXT.__oslogstring: 0x4ec
   __TEXT.__unwind_info: 0x1368
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   - /usr/lib/libobjc.A.dylib
   Functions: 1273
   Symbols:   3600
-  CStrings:  1006
+  CStrings:  1008
 
Functions:
~ -[VOSCommandManager _validateUserProfileDiscrepancies:] : 1396 -> 1436
~ -[VOSCommandProfile _rawCommandForTouchGesture:withResolver:] : 672 -> 776
~ -[VOSCommandProfile _rawCommandForKeyChord:withResolver:] : 588 -> 692
~ -[VOSCommandProfile availabilityForCommand:withResolver:] : 596 -> 616
~ -[VOSCommandProfile addGesture:toCommand:withResolver:] : 348 -> 872
~ -[VOSCommandProfile addKeyChord:toCommand:withResolver:] : 332 -> 932
CStrings:
+ "Removing gesture %@ from internal-only command %@ before assigning it to %@"
+ "Removing key chord %@ from internal-only command %@ before assigning it to %@"
```
