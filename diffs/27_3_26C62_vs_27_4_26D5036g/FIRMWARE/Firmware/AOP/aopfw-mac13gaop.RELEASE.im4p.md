## aopfw-mac13gaop.RELEASE.im4p

> `Firmware/AOP/aopfw-mac13gaop.RELEASE.im4p`

### Sections with Same Size but Changed Content

- `__TEXT.__chain_starts`
- `__DATA.__const`
- `__DATA._rtk_patchbay`
- `__DATA._rtk_mtab`
- `__DATA._spu_service`
- `__DATA._spu_endpoint`

```diff

-  __TEXT.__text: 0x74100
-  __TEXT.__const: 0x4640
-  __TEXT.__cstring: 0x1450e
+  __TEXT.__text: 0x74104
+  __TEXT.__const: 0x4630
+  __TEXT.__cstring: 0x1450c
   __TEXT.__init_offsets: 0x0
   __TEXT.__chain_starts: 0x2c
   __DATA._rtk_boot: 0x3000

   __DATA._rtk_ext_stack: 0x1800
   __DATA._rtk_heap: 0xe368
   __DATA.__const: 0x7880
-  __DATA.__data: 0x8648
+  __DATA.__data: 0x8640
   __DATA._rtk_patchbay: 0x333
   __DATA._rtk_mtab: 0x610
   __DATA.__version: 0x8
Functions:
~ sub_1055150 : 332 -> 336
~ sub_105862c -> sub_1058630 : 112 -> 116
~ sub_1059e40 -> sub_1059e48 : 120 -> 124
~ sub_10725c4 -> sub_10725d0 : 5864 -> 5856
CStrings:
+ "01:11:12"
+ "AppleSPUFirmware-2444.80.2~35"
+ "Dec  2 2026"
- "15:48:40"
- "AppleSPUFirmware-2444.60.12~459"
- "Nov 14 2026"
```
