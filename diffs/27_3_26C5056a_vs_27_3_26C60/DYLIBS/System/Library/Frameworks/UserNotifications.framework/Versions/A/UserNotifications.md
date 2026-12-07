## UserNotifications

> `/System/Library/Frameworks/UserNotifications.framework/Versions/A/UserNotifications`

```diff

 720.3.13.0.0
-  __TEXT.__text: 0x321d8
-  __TEXT.__objc_methlist: 0x38e8
+  __TEXT.__text: 0x3279c
+  __TEXT.__objc_methlist: 0x3938
   __TEXT.__cstring: 0x36c2
   __TEXT.__const: 0xe8
   __TEXT.__gcc_except_tab: 0x224
   __TEXT.__oslogstring: 0x207a
   __TEXT.__dlopen_cstrs: 0x8a
-  __TEXT.__unwind_info: 0x11d0
+  __TEXT.__unwind_info: 0x11e8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_catlist: 0x68
   __DATA_CONST.__objc_protolist: 0xb0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1d00
+  __DATA_CONST.__objc_selrefs: 0x1d38
   __DATA_CONST.__objc_protorefs: 0x38
   __DATA_CONST.__objc_superrefs: 0x138
   __DATA_CONST.__got: 0x3b8

   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 1404
-  Symbols:   2995
+  Functions: 1410
+  Symbols:   3007
   CStrings:  646
 
Symbols:
+ -[UNNotification(ClientSanitization) clientSanitizedNotification]
+ -[UNNotificationContent(ClientSanitization) clientSanitizedContent]
+ -[UNNotificationRequest(ClientSanitization) clientSanitizedRequest]
+ -[_UNNotificationCommunicationContext(ClientSanitization) clientSanitizedCommunicationContext]
+ -[_UNNotificationContact(ClientSanitization) clientSanitizedContact]
+ -[_UNNotificationContact(ClientSanitization) hasResolvedContactProperties]
+ __OBJC_$_CLASS_METHODS__UNNotificationContact(Private|ClientSanitization|UserNotifications_INPerson)
+ __OBJC_$_INSTANCE_METHODS_UNNotification(ClientSanitization)
+ __OBJC_$_INSTANCE_METHODS_UNNotificationContent(ClientSanitization|UserNotifications_INStartCallIntentIntent|UserNotifications_INSendMessageIntent|UserNotifications_INStartCallIntentIntent|UserNotifications_UNNotificationAttributedMessageContext)
+ __OBJC_$_INSTANCE_METHODS_UNNotificationRequest(ClientSanitization)
+ __OBJC_$_INSTANCE_METHODS__UNNotificationCommunicationContext(ClientSanitization|DEPRECATED)
+ __OBJC_$_INSTANCE_METHODS__UNNotificationContact(Private|ClientSanitization|UserNotifications_INPerson)
+ _objc_msgSend$clientSanitizedCommunicationContext
+ _objc_msgSend$clientSanitizedContact
+ _objc_msgSend$clientSanitizedContent
+ _objc_msgSend$clientSanitizedRequest
+ _objc_msgSend$hasResolvedContactProperties
+ _objc_msgSend$initWithCapacity:
- __OBJC_$_CLASS_METHODS__UNNotificationContact(Private|UserNotifications_INPerson)
- __OBJC_$_INSTANCE_METHODS_UNNotification
- __OBJC_$_INSTANCE_METHODS_UNNotificationContent(UserNotifications_INStartCallIntentIntent|UserNotifications_INSendMessageIntent|UserNotifications_INStartCallIntentIntent|UserNotifications_UNNotificationAttributedMessageContext)
- __OBJC_$_INSTANCE_METHODS_UNNotificationRequest
- __OBJC_$_INSTANCE_METHODS__UNNotificationCommunicationContext(DEPRECATED)
- __OBJC_$_INSTANCE_METHODS__UNNotificationContact(Private|UserNotifications_INPerson)
```
