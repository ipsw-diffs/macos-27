## CoreMediaIO

> `/System/Library/Frameworks/CoreMediaIO.framework/Versions/A/CoreMediaIO`

```diff

-5634.60.5.0.0
-  __TEXT.__text: 0xbe304
-  __TEXT.__objc_methlist: 0x224c
+5634.80.4.0.0
+  __TEXT.__text: 0xbed34
+  __TEXT.__objc_methlist: 0x225c
   __TEXT.__const: 0x95f
-  __TEXT.__cstring: 0x103e7
-  __TEXT.__oslogstring: 0xfc35
-  __TEXT.__gcc_except_tab: 0x6380
-  __TEXT.__dlopen_cstrs: 0x10e
-  __TEXT.__unwind_info: 0x3fe0
+  __TEXT.__cstring: 0x10720
+  __TEXT.__oslogstring: 0xfcce
+  __TEXT.__gcc_except_tab: 0x63d8
+  __TEXT.__dlopen_cstrs: 0x15e
+  __TEXT.__unwind_info: 0x4018
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x910
+  __DATA_CONST.__const: 0x948
   __DATA_CONST.__objc_classlist: 0xe8
   __DATA_CONST.__objc_protolist: 0x60
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x10
-  __DATA_CONST.__objc_selrefs: 0x10e8
+  __DATA_CONST.__objc_selrefs: 0x1110
   __DATA_CONST.__objc_superrefs: 0xe8
   __DATA_CONST.__objc_arraydata: 0x1c8
   __DATA_CONST.__got: 0x3d0
-  __AUTH_CONST.__const: 0x2628
-  __AUTH_CONST.__cfstring: 0x4ac0
-  __AUTH_CONST.__objc_const: 0x40d0
+  __AUTH_CONST.__const: 0x2648
+  __AUTH_CONST.__cfstring: 0x4bc0
+  __AUTH_CONST.__objc_const: 0x40f0
   __AUTH_CONST.__weak_auth_got: 0x28
   __AUTH_CONST.__objc_intobj: 0x18
   __AUTH_CONST.__objc_arrayobj: 0x78
-  __AUTH_CONST.__auth_got: 0xda0
-  __DATA.__objc_ivar: 0x3d8
+  __AUTH_CONST.__auth_got: 0xdc0
+  __DATA.__objc_ivar: 0x3dc
   __DATA.__data: 0x241
-  __DATA.__bss: 0x448
-  __DATA.__common: 0x98
+  __DATA.__bss: 0x460
+  __DATA.__common: 0xa0
   __DATA_DIRTY.__objc_data: 0x910
   __DATA_DIRTY.__data: 0x548
-  __DATA_DIRTY.__bss: 0x35c
+  __DATA_DIRTY.__bss: 0x364
   __DATA_DIRTY.__common: 0x148
   - /System/Library/Frameworks/AudioToolbox.framework/Versions/A/AudioToolbox
   - /System/Library/Frameworks/CoreAudio.framework/Versions/A/CoreAudio

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 3693
-  Symbols:   4252
-  CStrings:  2612
+  Functions: 3704
+  Symbols:   4277
+  CStrings:  2636
 
Symbols:
+ -[CMIOExtensionProvider handleCameraSensorLockoutNotification]
+ GCC_except_table133
+ GCC_except_table155
+ GCC_except_table158
+ GCC_except_table165
+ GCC_except_table169
+ GCC_except_table179
+ GCC_except_table181
+ GCC_except_table185
+ GCC_except_table192
+ GCC_except_table194
+ GCC_except_table196
+ GCC_except_table203
+ GCC_except_table205
+ GCC_except_table212
+ GCC_except_table217
+ GCC_except_table219
+ GCC_except_table224
+ GCC_except_table230
+ GCC_except_table235
+ GCC_except_table247
+ _NSSelectorFromString
+ _OBJC_IVAR_$_CMIOExtensionProvider._sensorLockoutNotificationListener
+ _TightbeamLibrary
+ _TightbeamLibraryCore.frameworkLibrary
+ ___52-[CMIOExtensionProvider initWithSource:clientQueue:]_block_invoke
+ ___62-[CMIOExtensionProvider handleCameraSensorLockoutNotification]_block_invoke
+ ___TightbeamLibraryCore_block_invoke
+ ___block_descriptor_32_e40_v16?0"STMutableMediaStatusDomainData"8l
+ ___getSTMutableMediaStatusDomainDataClass_block_invoke
+ ___gettb_daemon_notification_registerSymbolLoc_block_invoke
+ ___gettb_daemon_notification_unregisterSymbolLoc_block_invoke
+ _audit_stringTightbeam
+ _dlerror
+ _dlsym
+ _getSTMutableMediaStatusDomainDataClass.softClass
+ _gettb_daemon_notification_registerSymbolLoc.ptr
+ _gettb_daemon_notification_unregisterSymbolLoc.ptr
+ _objc_msgSend$dictionaryWithContentsOfFile:
+ _objc_msgSend$handleCameraSensorLockoutNotification
+ _objc_msgSend$stringByAppendingPathComponent:
+ _objc_msgSend$stringByAppendingPathExtension:
+ _sProprietaryDefaultsDomainsLock
- GCC_except_table154
- GCC_except_table162
- GCC_except_table164
- GCC_except_table168
- GCC_except_table177
- GCC_except_table184
- GCC_except_table191
- GCC_except_table193
- GCC_except_table195
- GCC_except_table202
- GCC_except_table204
- GCC_except_table211
- GCC_except_table216
- GCC_except_table218
- GCC_except_table223
- GCC_except_table229
- GCC_except_table234
- GCC_except_table246
CStrings:
+ "%@.conclave"
+ "%s:%d:%s Handling %s"
+ "%s:%d:%s Installing listener for %s"
+ "%s:%d:%s Recevied notification for %s"
+ "%s:%d:%s Setting setCameraSensorDeniedUntilReboot to YES for because notified of %s"
+ "-[CMIOExtensionProvider handleCameraSensorLockoutNotification]"
+ "-[CMIOExtensionProvider handleCameraSensorLockoutNotification]_block_invoke"
+ "-[CMIOExtensionProvider initWithSource:clientQueue:]_block_invoke"
+ "/System/Library/LaunchDaemons"
+ "/System/Library/PrivateFrameworks/Tightbeam.framework/Contents/MacOS/Tightbeam"
+ "Class getSTMutableMediaStatusDomainDataClass(void)_block_invoke"
+ "DaemonNotifications"
+ "Label"
+ "STMutableMediaStatusDomainData"
+ "XPC_SERVICE_NAME"
+ "_Conclave"
+ "com.apple.eic.sensorlockout.cam"
+ "plist"
+ "setCameraSensorDeniedUntilReboot:"
+ "softlink:o:path:/System/Library/PrivateFrameworks/Tightbeam.framework/Tightbeam"
+ "tb_daemon_listener_t softLinked_tb_daemon_notification_register(const char *, dispatch_queue_t, void (^)(void))"
+ "tb_daemon_notification_register"
+ "tb_daemon_notification_unregister"
+ "void *TightbeamLibrary(void)"
+ "void softLinked_tb_daemon_notification_unregister(tb_daemon_listener_t)"
+ "\xf0q"
- "%s:%d:%s SetProperty - %@"
- "\xf0a"
```
