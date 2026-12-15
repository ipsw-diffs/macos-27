## aopfw-mac14jaop.RELEASE.im4p

> `Firmware/AOP/aopfw-mac14jaop.RELEASE.im4p`

### Sections with Same Size but Changed Content

- `__DATA.__const`
- `__DATA.__data`
- `__DATA._rtk_patchbay`
- `__DATA._rtk_mtab`
- `__DATA.__version`
- `__DATA._spu_service`
- `__DATA._spu_endpoint`

```diff

-  __TEXT.__text: 0x83c84
-  __TEXT.__const: 0x52b0
-  __TEXT.__cstring: 0x618a
+  __TEXT.__text: 0x83c88
+  __TEXT.__const: 0x52a0
+  __TEXT.__cstring: 0x6188
   __TEXT.__init_offsets: 0x0
   __TEXT.__chain_starts: 0x2c
   __DATA._rtk_boot: 0x2000
Functions:
~ sub_10624e0 : 332 -> 336
~ sub_1066d1c -> sub_1066d20 : 112 -> 116
~ sub_106853c -> sub_1068544 : 120 -> 124
~ sub_1082248 -> sub_1082254 : 5256 -> 5248
~ sub_1083b28 -> sub_1083b2c : 348 -> 356
CStrings:
+ "01:11:35"
+ "AppleSPUFirmware-2444.80.2~35"
+ "Dec  2 2026"
- "15:49:02"
- "AppleSPUFirmware-2444.60.12~459"
- "Nov 14 2026"
```
