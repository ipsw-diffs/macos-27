## MediaRemote

> `/System/Library/PrivateFrameworks/MediaRemote.framework/Versions/A/MediaRemote`

```diff

-4026.340.1.0.0
-  __TEXT.__text: 0x313d98
-  __TEXT.__objc_methlist: 0x2bc1c
+4026.400.13.0.0
+  __TEXT.__text: 0x3144c8
+  __TEXT.__objc_methlist: 0x2bc4c
   __TEXT.__const: 0x6c8
-  __TEXT.__cstring: 0x2c8b5
-  __TEXT.__oslogstring: 0xd653
-  __TEXT.__gcc_except_tab: 0x594c
+  __TEXT.__cstring: 0x2c8f2
+  __TEXT.__oslogstring: 0xd6ee
+  __TEXT.__gcc_except_tab: 0x5944
   __TEXT.__dlopen_cstrs: 0x40b
   __TEXT.__ustring: 0x7b8
-  __TEXT.__unwind_info: 0xe440
+  __TEXT.__unwind_info: 0xe468
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x4c10
+  __DATA_CONST.__const: 0x4c18
   __DATA_CONST.__objc_classlist: 0x11c8
   __DATA_CONST.__objc_catlist: 0x68
   __DATA_CONST.__objc_protolist: 0x228
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xf2c0
+  __DATA_CONST.__objc_selrefs: 0xf2d8
   __DATA_CONST.__objc_protorefs: 0x80
   __DATA_CONST.__objc_superrefs: 0xff8
   __DATA_CONST.__objc_arraydata: 0x260
   __DATA_CONST.__got: 0x1428
-  __AUTH_CONST.__const: 0xa5f0
+  __AUTH_CONST.__const: 0xa620
   __AUTH_CONST.__cfstring: 0x241c0
-  __AUTH_CONST.__objc_const: 0x46c00
+  __AUTH_CONST.__objc_const: 0x46c20
   __AUTH_CONST.__objc_intobj: 0x510
   __AUTH_CONST.__objc_arrayobj: 0x180
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH_CONST.__auth_got: 0xab0
+  __AUTH_CONST.__auth_got: 0xac0
   __AUTH.__objc_data: 0x5d70
-  __DATA.__objc_ivar: 0x3350
+  __DATA.__objc_ivar: 0x3354
   __DATA.__data: 0x1a08
   __DATA.__bss: 0x8c8
   __DATA.__common: 0x8

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 20706
-  Symbols:   34565
-  CStrings:  6555
+  Functions: 20718
+  Symbols:   34584
+  CStrings:  6558
 
Symbols:
+ +[MRConcreteEndpoint connectionTypeForDesignatedGroupLeader:]
+ -[MRConcreteEndpoint initWithDesignatedGroupLeader:outputDevices:groupIDOverride:]
+ -[MRConcreteEndpoint initWithDesignatedGroupLeader:outputDevices:groupIDOverride:connectionType:]
+ -[MRExternalDevice undiscoverableBehavior]
+ -[MRMediaRemoteServiceClient _invalidateCachedActivePlayerPath]
+ -[MRMediaRemoteServiceClient _onQueue_invalidateActivePlayerPathIfStale]
+ -[MRMediaRemoteServiceClient _registerActivePlayerPathNotifyToken]
+ -[NSArray(MRAVAdditions) mr_containsAVOutputDeviceWithUIDs:inOutputContext:]
+ -[NSArray(MRAVAdditions) mr_containsOutputDeviceWithUIDs:]
+ _OBJC_IVAR_$_MRMediaRemoteServiceClient._activePlayerPathNotifyToken
+ __MRActivePlayerPathDidChangeNotifyName
+ __OBJC_$_CLASS_METHODS_MRConcreteEndpoint
+ ___58-[NSArray(MRAVAdditions) mr_containsOutputDeviceWithUIDs:]_block_invoke
+ ___58-[NSArray(MRAVAdditions) mr_containsOutputDeviceWithUIDs:]_block_invoke_2
+ ___63-[MRMediaRemoteServiceClient _invalidateCachedActivePlayerPath]_block_invoke
+ ___76-[NSArray(MRAVAdditions) mr_containsAVOutputDeviceWithUIDs:inOutputContext:]_block_invoke
+ ___block_descriptor_120_e8_32s40s48s56s64bs72r80r88r96r104r_e63_v40?0"NSDictionary"8"NSArray"16"MRAVEndpoint"24"NSError"32l
+ ___block_descriptor_48_e8_32s40s_e24_B16?0"AVOutputDevice"8l
+ ___copy_helper_block_e8_32s40s48s56s64b72r80r88r96r104r
+ ___destroy_helper_block_e8_32s40s48s56s64s72r80r88r96r104r
+ _notify_check
+ _notify_register_check
+ _objc_msgSend$connectionTypeForDesignatedGroupLeader:
+ _objc_msgSend$initWithDesignatedGroupLeader:outputDevices:groupIDOverride:connectionType:
+ _objc_msgSend$mr_containsOutputDeviceWithUIDs:
- -[MRConcreteEndpoint initWithDesignatedGroupLeader:outputDevices:preferredSuffix:]
- -[MRConcreteEndpoint initWithDesignatedGroupLeader:outputDevices:preferredSuffix:connectionType:]
- -[MRExternalDevice disconnectWhenUndiscoverable]
- GCC_except_table114
- ___block_descriptor_112_e8_32s40s48s56s64s72bs80r88r96r104r_e46_v32?0"NSArray"8"MRAVEndpoint"16"NSError"24l
- _objc_msgSend$initWithDesignatedGroupLeader:outputDevices:preferredSuffix:connectionType:
CStrings:
+ "Failed to register for activePlayerPath change notify token"
+ "Invalidating cached activePlayerPath <%{public}@>: activePlayerPath changed since last checked"
+ "com.apple.mediaremote.internal.activePlayerPathDidChange"
```
