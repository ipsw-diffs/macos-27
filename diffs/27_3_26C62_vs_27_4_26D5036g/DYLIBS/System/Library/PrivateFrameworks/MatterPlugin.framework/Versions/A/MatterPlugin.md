## MatterPlugin

> `/System/Library/PrivateFrameworks/MatterPlugin.framework/Versions/A/MatterPlugin`

```diff

-93.3.1.0.0
-  __TEXT.__text: 0x4e53c
+93.4.1.0.0
+  __TEXT.__text: 0x4e638
   __TEXT.__objc_methlist: 0x4aac
-  __TEXT.__const: 0xf8
+  __TEXT.__const: 0x100
   __TEXT.__cstring: 0x1416
-  __TEXT.__oslogstring: 0x5cc9
+  __TEXT.__oslogstring: 0x5cf5
   __TEXT.__gcc_except_tab: 0x1bd8
   __TEXT.__unwind_info: 0x1730
   __TEXT.__objc_stubs: 0x0

   - /usr/lib/libobjc.A.dylib
   Functions: 1772
   Symbols:   3593
-  CStrings:  616
+  CStrings:  617
 
Functions:
~ -[MTRPluginResidentClientSession initWithTransport:workQueue:sessionID:homeID:peerAddress:] : 600 -> 736
~ -[MTRPluginResidentClientSession _sendMessageToHomeWithID:messageType:pbCodable:timeout:metric:errorBlock:replyBlock:] : 1060 -> 1172
~ -[MTRPluginProtobufOverModernTransport _sendMessageToRemotePeer:peerDestination:timeout:] : 1048 -> 1052
CStrings:
+ "%@ Attempting to send message %@ type %d (%@) size %lu to homeID: %@"
+ "%@ Created session for peer: %{private}@"
+ "%@ device nodeID %@ relaying coalesced attribute report (%lu entries, %lu in-flight)"
- "%@ Attempting to send message %@ to homeID: %@, destination: %{private}@"
- "%@ device %@ relaying coalesced attribute report (%lu entries, %lu in-flight)"
```
