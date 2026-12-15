## com.apple.DriverKit-AppleBCMWLAN

> `/System/Library/DriverExtensions/com.apple.DriverKit-AppleBCMWLAN.dext/com.apple.DriverKit-AppleBCMWLAN`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA.__data`

```diff

-1586.2.0.0.0
-  __TEXT.__text: 0x28805c
+1588.1.0.0.0
+  __TEXT.__text: 0x2881b8
   __TEXT.__auth_stubs: 0x25b0
   __TEXT.__init_offsets: 0x1c0
-  __TEXT.__cstring: 0x82e16
+  __TEXT.__cstring: 0x82e5b
   __TEXT.__const: 0x3d858
   __TEXT.__unwind_info: 0xa468
   __TEXT.__eh_frame: 0x38

   - /System/DriverKit/usr/lib/libc++.dylib
   Functions: 14214
   Symbols:   10309
-  CStrings:  13098
+  CStrings:  13101
 
Functions:
~ __ZN28AppleBCMWLANBusInterfacePCIe17parseTrapMiniDumpER23apple80211_fw_trap_infoPh : 400 -> 748
CStrings:
+ "\"AppleBCMWLANV3_driverkit-1588.1\""
+ "/^sdk/System/DriverKit/System/Library/PrivateFrameworks/IO80211DriverKit.framework/PrivateHeaders/IO80211Util.h"
+ "AppleBCMWLANV3_driverkit-1588.1"
+ "Dec  3 2026 18:16:21"
+ "[dk] %s@%d:Error: Trap Info TLV BACKTRACE length %d exceeds dest size %zu, truncating\n"
+ "[dk] %s@%d:Error: Trap Info TLV CPU_REGS length %d exceeds dest size %zu, truncating\n"
+ "[dk] %s@%d:Error: Trap Info TLV TRAPTYPE length %d exceeds dest size %zu, truncating\n"
- "\"AppleBCMWLANV3_driverkit-1586.2\""
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/DriverKit.platform/Developer/SDKs/DriverKit.MacOSX27.3.Internal.sdk/System/DriverKit/System/Library/PrivateFrameworks/IO80211DriverKit.framework/PrivateHeaders/IO80211Util.h"
- "AppleBCMWLANV3_driverkit-1586.2"
- "Nov 14 2026 16:50:35"
```
