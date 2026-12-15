## aopfw-mac14gaop.RELEASE.im4p

> `Firmware/AOP/aopfw-mac14gaop.RELEASE.im4p`

### Sections with Same Size but Changed Content

- `__DATA.__const`
- `__DATA._rtk_mtab`
- `__DATA._rtk_patchbay`
- `__DATA.__version`
- `__DATA._spu_service`
- `__DATA._spu_endpoint`

```diff

-  __TEXT.__text: 0x87c44
-  __TEXT.__const: 0x5538
-  __TEXT.__cstring: 0x6aa8
+  __TEXT.__text: 0x87c48
+  __TEXT.__const: 0x5528
+  __TEXT.__cstring: 0x6aa6
   __TEXT.__init_offsets: 0x0
   __TEXT.__chain_starts: 0x2c
   __DATA._rtk_boot: 0x3000

   __DATA._rtk_ext_stack: 0x1800
   __DATA._rtk_heap: 0x14b68
   __DATA.__const: 0x8cb8
-  __DATA.__data: 0x96e8
+  __DATA.__data: 0x96e0
   __DATA._rtk_mtab: 0x6b8
   __DATA._rtk_patchbay: 0x306
   __DATA.__version: 0x8
Functions:
~ sub_1066580 : 332 -> 336
~ sub_106adb4 -> sub_106adb8 : 112 -> 116
~ sub_106c5d4 -> sub_106c5dc : 120 -> 124
~ sub_1086300 -> sub_108630c : 5100 -> 5092
~ sub_1087ae8 -> sub_1087aec : 348 -> 356
CStrings:
+ "01:11:35"
+ "AppleSPUFirmware-2444.80.2~35"
+ "Dec  2 2026"
- "15:49:02"
- "AppleSPUFirmware-2444.60.12~459"
- "Nov 14 2026"
```
