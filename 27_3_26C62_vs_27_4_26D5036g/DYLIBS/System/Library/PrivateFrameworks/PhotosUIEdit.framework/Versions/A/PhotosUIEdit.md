## PhotosUIEdit

> `/System/Library/PrivateFrameworks/PhotosUIEdit.framework/Versions/A/PhotosUIEdit`

```diff

-921.0.104.0.0
-  __TEXT.__text: 0xd3398
+930.0.120.0.0
+  __TEXT.__text: 0xd3384
   __TEXT.__objc_methlist: 0x447c
   __TEXT.__const: 0x6524
   __TEXT.__dlopen_cstrs: 0x58

   __TEXT.__swift5_reflstr: 0x269d
   __TEXT.__swift5_builtin: 0x12c
   __TEXT.__swift5_assocty: 0x5b8
-  __TEXT.__cstring: 0x6299
+  __TEXT.__cstring: 0x6296
   __TEXT.__swift5_capture: 0xdb8
   __TEXT.__swift5_proto: 0x210
   __TEXT.__swift5_types: 0x1a4
Symbols:
+ +[PEEditAIToolCompletedEventBuilder sendEventForCleanupTool:requestDuration:result:guardrailReasons:generativeModel:interactionMode:interactionModeSelection:modelResolution:]
+ +[PEEditAIToolCompletedEventBuilder sendEventForTool:requestDuration:result:guardrailReasons:sourceTab:interactionCount:generativeModel:interactionMode:interactionModeSelection:modelResolution:]
+ _objc_msgSend$sendEventForTool:requestDuration:result:guardrailReasons:sourceTab:interactionCount:generativeModel:interactionMode:interactionModeSelection:modelResolution:
- +[PEEditAIToolCompletedEventBuilder sendEventForCleanupTool:requestDuration:result:guardrailReasons:generativeModel:interactionMode:userSelectedInteractionMode:modelResolution:]
- +[PEEditAIToolCompletedEventBuilder sendEventForTool:requestDuration:result:guardrailReasons:sourceTab:interactionCount:generativeModel:interactionMode:userSelectedInteractionMode:modelResolution:]
- _objc_msgSend$sendEventForTool:requestDuration:result:guardrailReasons:sourceTab:interactionCount:generativeModel:interactionMode:userSelectedInteractionMode:modelResolution:
Functions:
~ +[PEEditAIToolCompletedEventBuilder sendEventForTool:requestDuration:result:guardrailReasons:generativeModel:] : 56 -> 52
~ +[PEEditAIToolCompletedEventBuilder sendEventForTool:requestDuration:result:guardrailReasons:sourceTab:generativeModel:] : 52 -> 48
~ +[PEEditAIToolCompletedEventBuilder sendEventForTool:requestDuration:result:guardrailReasons:interactionCount:generativeModel:] : 56 -> 52
~ +[PEEditAIToolCompletedEventBuilder sendEventForCleanupTool:requestDuration:result:guardrailReasons:generativeModel:interactionMode:userSelectedInteractionMode:modelResolution:] -> +[PEEditAIToolCompletedEventBuilder sendEventForCleanupTool:requestDuration:result:guardrailReasons:generativeModel:interactionMode:interactionModeSelection:modelResolution:] : 64 -> 60
~ +[PEEditAIToolCompletedEventBuilder sendEventForTool:requestDuration:result:guardrailReasons:sourceTab:interactionCount:generativeModel:interactionMode:userSelectedInteractionMode:modelResolution:] -> +[PEEditAIToolCompletedEventBuilder sendEventForTool:requestDuration:result:guardrailReasons:sourceTab:interactionCount:generativeModel:interactionMode:interactionModeSelection:modelResolution:] : 812 -> 808
CStrings:
+ "interactionModeSelection"
- "userSelectedInteractionMode"
```
