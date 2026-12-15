## callservicesd

> `/System/Library/PrivateFrameworks/TelephonyUtilities.framework/callservicesd`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`
- `__TEXT.__swift5_entry`
- `__TEXT.__swift5_builtin`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_types`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`

```diff

-1626.300.62.0.0
-  __TEXT.__text: 0x51de88
-  __TEXT.__auth_stubs: 0x5ea0
-  __TEXT.__objc_stubs: 0x3bdc0
-  __TEXT.__objc_methlist: 0x29874
+1626.400.1.0.0
+  __TEXT.__text: 0x51f414
+  __TEXT.__auth_stubs: 0x5eb0
+  __TEXT.__objc_stubs: 0x3be20
+  __TEXT.__objc_methlist: 0x298c4
   __TEXT.__objc_classname: 0x54c9
-  __TEXT.__objc_methname: 0x6e147
+  __TEXT.__objc_methname: 0x6e237
   __TEXT.__cstring: 0x1ccf9
-  __TEXT.__objc_methtype: 0x13627
-  __TEXT.__const: 0xfe70
-  __TEXT.__oslogstring: 0x51461
+  __TEXT.__objc_methtype: 0x13647
+  __TEXT.__const: 0xfe80
+  __TEXT.__oslogstring: 0x516e1
   __TEXT.__gcc_except_tab: 0x21f0
   __TEXT.__ustring: 0x10
-  __TEXT.__swift5_typeref: 0x8f6a
+  __TEXT.__swift5_typeref: 0x8f7c
   __TEXT.__swift5_entry: 0x8
-  __TEXT.__constg_swiftt: 0x8ffc
+  __TEXT.__constg_swiftt: 0x9004
   __TEXT.__swift5_builtin: 0x6a4
-  __TEXT.__swift5_reflstr: 0x7e70
-  __TEXT.__swift5_fieldmd: 0x69f0
+  __TEXT.__swift5_reflstr: 0x7e80
+  __TEXT.__swift5_fieldmd: 0x6a08
   __TEXT.__swift5_assocty: 0x888
   __TEXT.__swift5_proto: 0x95c
   __TEXT.__swift5_types: 0x674

   __TEXT.__swift_as_entry: 0x394
   __TEXT.__swift_as_ret: 0x3b0
   __TEXT.__swift_as_cont: 0x75c
-  __TEXT.__swift5_capture: 0x8ce4
+  __TEXT.__swift5_capture: 0x8d14
   __TEXT.__swift5_mpenum: 0x34
-  __TEXT.__unwind_info: 0x12b58
+  __TEXT.__unwind_info: 0x12b90
   __TEXT.__eh_frame: 0xbf58
-  __DATA_CONST.__const: 0x25ef0
+  __DATA_CONST.__const: 0x25f68
   __DATA_CONST.__cfstring: 0xc4a0
   __DATA_CONST.__objc_classlist: 0xc10
   __DATA_CONST.__objc_catlist: 0x148

   __DATA_CONST.__objc_arraydata: 0x38
   __DATA_CONST.__objc_dictobj: 0x28
   __DATA_CONST.__objc_arrayobj: 0x18
-  __DATA_CONST.__auth_got: 0x2f60
+  __DATA_CONST.__auth_got: 0x2f68
   __DATA_CONST.__got: 0x2798
   __DATA_CONST.__auth_ptr: 0x1350
-  __DATA.__objc_const: 0x3df68
-  __DATA.__objc_selrefs: 0x134f0
-  __DATA.__objc_ivar: 0x1fc8
-  __DATA.__objc_data: 0xd8d0
-  __DATA.__data: 0xfac0
+  __DATA.__objc_const: 0x3dfb8
+  __DATA.__objc_selrefs: 0x13500
+  __DATA.__objc_ivar: 0x1fcc
+  __DATA.__objc_data: 0xd8d8
+  __DATA.__data: 0xfad0
   __DATA.__bss: 0xf5e4
   __DATA.__common: 0xa71
   - /System/Library/Frameworks/AVFAudio.framework/Versions/A/AVFAudio

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 28307
-  Symbols:   3004
-  CStrings:  24177
+  Functions: 28332
+  Symbols:   3005
+  CStrings:  24190
 
Symbols:
+ _TUMinimumSupportedSharePlayProtocolVersion
CStrings:
+ "At least one participant in conversation %@ does not support SharePlay. Invalidating session %@"
+ "Keep conduit alive inputs: activeConversation=%d continuityCamera=%d"
+ "Not adding activity session, as not all participants are on the latest SharePlay version"
+ "Not enforcing shareplay version check due to server over-ride"
+ "Not relaying continuity session conversation %@"
+ "Received create simulated conversation with handles %@ video %@"
+ "Relaying continuity session conversation %@ as removed"
+ "Seeding callGroupUUID %@ from join request for call %@"
+ "TB,N,GisLocallyCreated,V_locallyCreated"
+ "Vv28@0:8@\"NSArray\"16B24"
+ "[WARN] All active participants in the call are not on minimum supported shareplay version"
+ "[WARN] One or more participant on %@ is on an older share play protocol %@ version %@"
+ "createIncomingConversationWithHandles:video:"
+ "hasActiveConversation"
+ "isContinuityCameraInSession"
- "Received create simulated conversation with handles %@"
- "createIncomingConversationWithHandles:"
```
