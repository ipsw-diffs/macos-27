## uarpassetmanagerd

> `/usr/libexec/uarpassetmanagerd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__gcc_except_tab`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

-1587.60.14.0.0
-  __TEXT.__text: 0x30120
+1587.61.2.0.0
+  __TEXT.__text: 0x300f8
   __TEXT.__auth_stubs: 0x530
   __TEXT.__objc_stubs: 0x2960
   __TEXT.__objc_methlist: 0x14fc

   __TEXT.__objc_classname: 0x341
   __TEXT.__objc_methtype: 0x897
   __TEXT.__gcc_except_tab: 0x11c
-  __TEXT.__unwind_info: 0x800
+  __TEXT.__unwind_info: 0x808
   __DATA_CONST.__const: 0x2d88
   __DATA_CONST.__cfstring: 0x3100
   __DATA_CONST.__objc_classlist: 0x98

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 527
-  Symbols:   1749
+  Functions: 528
+  Symbols:   1750
   CStrings:  1282
 
Symbols:
+ /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetManagerServiceInstance-3926308cb7e830d12459d1aebac9adbd.o
+ _clearSeedEnablementForCustomerBuilds
- /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Binaries/AppleAccessoryManager/install/TempContent/Objects/AppleAccessoryManager.build/uarpassetmanagerd.build/Objects-normal/arm64e/UARPAssetManagerServiceInstance-b37f03c16b6cffc458d9b7aa41f29b05.o
Functions:
~ -[AUDeveloperSettingsDatabase isSeedParticipationEnabled:] : 352 -> 304
+ _clearSeedEnablementForCustomerBuilds
~ -[UARPAssetManagerController initWithIdleTimeout:] : 1164 -> 1168
```
