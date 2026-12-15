## Disk Utility

> `/System/Applications/Utilities/Disk Utility.app/Contents/MacOS/Disk Utility`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-2605.0.0.0.0
-  __TEXT.__text: 0x94f0c
+2606.4.1.0.0
+  __TEXT.__text: 0x93948
   __TEXT.__auth_stubs: 0x8e0
-  __TEXT.__objc_stubs: 0x11b20
+  __TEXT.__objc_stubs: 0x11b00
   __TEXT.__objc_methlist: 0x99f4
-  __TEXT.__cstring: 0x7a48
+  __TEXT.__cstring: 0x798b
   __TEXT.__objc_classname: 0xc74
-  __TEXT.__objc_methname: 0x196ca
+  __TEXT.__objc_methname: 0x196d5
   __TEXT.__objc_methtype: 0x3e75
   __TEXT.__const: 0x298
-  __TEXT.__gcc_except_tab: 0xeec
+  __TEXT.__gcc_except_tab: 0xe90
   __TEXT.__ustring: 0x136
   __TEXT.__oslogstring: 0x32
-  __TEXT.__unwind_info: 0x2308
-  __DATA_CONST.__const: 0x1df8
+  __TEXT.__unwind_info: 0x22f0
+  __DATA_CONST.__const: 0x1d28
   __DATA_CONST.__cfstring: 0x9100
   __DATA_CONST.__objc_classlist: 0x320
   __DATA_CONST.__objc_catlist: 0x30

   __DATA_CONST.__objc_doubleobj: 0x30
   __DATA_CONST.__objc_intobj: 0xa8
   __DATA_CONST.__auth_got: 0x480
-  __DATA_CONST.__got: 0x890
-  __DATA.__objc_const: 0xf5b0
-  __DATA.__objc_selrefs: 0x6460
-  __DATA.__objc_ivar: 0xaec
+  __DATA_CONST.__got: 0x888
+  __DATA.__objc_const: 0xf5e0
+  __DATA.__objc_selrefs: 0x6458
+  __DATA.__objc_ivar: 0xaf0
   __DATA.__objc_data: 0x1f40
   __DATA.__data: 0xe58
   __DATA.__bss: 0x100

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsandbox.1.dylib
-  Functions: 3051
+  Functions: 3047
   Symbols:   458
   CStrings:  6268
 
CStrings:
+ "Erase Mac"
+ "TB,V_isDiskImageWholeDisk"
+ "You can use Erase Assistant in Transfer or Reset settings to safely erase and restore your Mac to factory settings."
+ "_isDiskImageWholeDisk"
+ "initWithNumBlocks:volumeName:format:fsFormat:"
+ "isDiskImageWholeDisk"
+ "setIsDiskImageWholeDisk:"
- "APFS Fusion Drive"
- "You can use Transfer or Reset settings to migrate or erase this Mac. Migration Assistant helps you transfer your documents, settings, apps, and user accounts from this Mac to another Mac. Erase Assistant helps you safely erase and restore your Mac to factory settings."
- "apfsFusionDriveLikeContainerOnWholeDisk:"
- "initWithNumBlocks:volumeName:format:"
- "isFusion"
- "physicalDeviceContainsAPFSFusionLikeDisk:"
- "q24@?0@\"SKDisk\"8@\"SKDisk\"16"
```
