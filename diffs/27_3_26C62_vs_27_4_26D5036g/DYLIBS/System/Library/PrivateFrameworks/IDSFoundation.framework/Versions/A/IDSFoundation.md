## IDSFoundation

> `/System/Library/PrivateFrameworks/IDSFoundation.framework/Versions/A/IDSFoundation`

```diff

-2003.300.71.0.0
-  __TEXT.__text: 0x4fcf68
-  __TEXT.__objc_methlist: 0x1b614
-  __TEXT.__const: 0x40c80
-  __TEXT.__cstring: 0x34aad
-  __TEXT.__oslogstring: 0x2b01a
-  __TEXT.__gcc_except_tab: 0xb8c8
+2003.400.1.0.0
+  __TEXT.__text: 0x4fe438
+  __TEXT.__objc_methlist: 0x1b644
+  __TEXT.__const: 0x40c90
+  __TEXT.__cstring: 0x34c3d
+  __TEXT.__oslogstring: 0x2b34a
+  __TEXT.__gcc_except_tab: 0xb8ec
   __TEXT.__dlopen_cstrs: 0xac
   __TEXT.__ustring: 0x188
   __TEXT.__swift5_typeref: 0xbbf2

   __TEXT.__swift5_acfuncs: 0x1cc
   __TEXT.__swift5_mpenum: 0x164
   __TEXT.__swift5_types2: 0x20
-  __TEXT.__unwind_info: 0x19cf0
+  __TEXT.__unwind_info: 0x19d10
   __TEXT.__eh_frame: 0x1698c
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __DATA_CONST.__objc_catlist: 0x50
   __DATA_CONST.__objc_protolist: 0x1f0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xad08
+  __DATA_CONST.__objc_selrefs: 0xad28
   __DATA_CONST.__objc_protorefs: 0xb0
   __DATA_CONST.__objc_superrefs: 0xb10
   __DATA_CONST.__objc_arraydata: 0x1558
   __DATA_CONST.__got: 0x1430
   __AUTH_CONST.__const: 0x1d068
-  __AUTH_CONST.__cfstring: 0x2c6e0
-  __AUTH_CONST.__objc_const: 0x3e650
+  __AUTH_CONST.__cfstring: 0x2c7c0
+  __AUTH_CONST.__objc_const: 0x3e690
   __AUTH_CONST.__objc_intobj: 0xbb8
   __AUTH_CONST.__objc_doubleobj: 0x20
   __AUTH_CONST.__objc_dictobj: 0x78

   __AUTH_CONST.__auth_got: 0x2758
   __AUTH.__objc_data: 0xa4a8
   __AUTH.__data: 0xadb0
-  __DATA.__objc_ivar: 0x28e4
+  __DATA.__objc_ivar: 0x28ec
   __DATA.__data: 0xf250
   __DATA.__crash_info: 0x148
   __DATA.__bss: 0x68030

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 32123
-  Symbols:   4988
-  CStrings:  8256
+  Functions: 32127
+  Symbols:   4991
+  CStrings:  8272
 
Symbols:
+ _IDSLinkPacketBufferCreateTestCommand
+ _OBJC_IVAR_$_IDSGFTGL._deferredRemoteRelayInterfaceInfo
+ _OBJC_IVAR_$_IDSGFTGL._sessionDisallowsP2P
CStrings:
+ "Anqe Qrtest"
+ "Anqe Qrtest Watch"
+ "IDSGLLinkEngineCommon.linkDidFail: %s: not awaiting a connect (%s); ignoring server error %ld"
+ "IDSGLLinkEngineCommon.linkDidFail: %s: refused with server error %ld after %ld retries; leaving it failed"
+ "IDSGLLinkEngineCommon.offerAgainAfterConnectBackoff: %s: connect request %s (%ld attempt(s) in a row came back with nothing); connectable again, but not before %s"
+ "IDSGLLinkEngineCommon.offerAgainAfterConnectBackoff: %s: no link"
+ "IDSGLLinkEngineCommon.offerAgainAfterConnectBackoff: %s: not awaiting a connect (%s); nothing to report"
+ "[U+1] P2P is disallowed by the session."
+ "[U+1] There are multiple relaySessionIDs - cannot use this relayInterface Info yet"
+ "[U+1] There is no relaySessionID found - cannot use this relayInterface Info yet"
+ "[U+1] _applyRemoteRelayInterfaceInfo: couldn't get any candidate pairs, return"
+ "[U+1] _applyRemoteRelayInterfaceInfo: keeping it until a shared relay link connects"
+ "[U+1] _processCommandRelayInterfaceInfo: our RelayInterfaceInfo timed out but the peer's arrived; sending ours again"
+ "[U+1] applying the RelayInterfaceInfo kept from before %@ connected"
+ "_setCandidatePairConnected: no linkID for %@, not announcing it"
+ "allocbind for link %@ got server error %d; LinkEngine retries it after its connect back-off"
+ "com.apple.private.alloy.anqe.qrtest"
+ "com.apple.private.alloy.anqe.qrtest.watch"
+ "setInitialRemoteDeviceVersion: version: %u"
+ "skip sending link disconnected for %@: linkID %d is no longer its own."
+ "was not attempted"
+ "was refused with server error "
- "IDSGLLinkEngineCommon.linkConnectNotAttempted: %s: connect request was not attempted (%ld attempt(s) in a row came back with nothing); connectable again, but not before %s"
- "IDSGLLinkEngineCommon.linkConnectNotAttempted: %s: no link"
- "IDSGLLinkEngineCommon.linkConnectNotAttempted: %s: not awaiting a connect (%s); nothing to report"
- "[U+1] There are multiple relaySessionIDs - ignore this relayInterface Info"
- "[U+1] There is no relaySessionID found - ignore this relayInterface Info"
- "[U+1] _processCommandRelayInterfaceInfo: couldn't get any candidate pairs, return"
```
