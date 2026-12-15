## aopfw-mac15gaop.RELEASE.im4p

> `Firmware/AOP/aopfw-mac15gaop.RELEASE.im4p`

### Sections with Same Size but Changed Content

- `__DATA.__const`
- `__DATA.__data`
- `__DATA._rtk_mtab`
- `__DATA._rtk_patchbay`
- `__DATA.__version`
- `__DATA._spu_service`
- `__DATA._spu_endpoint`

```diff

-  __TEXT.__text: 0x8aab0
-  __TEXT.__const: 0x5620
-  __TEXT.__cstring: 0x6d85
+  __TEXT.__text: 0x8aab4
+  __TEXT.__const: 0x5610
+  __TEXT.__cstring: 0x6d83
   __TEXT.__init_offsets: 0x0
   __TEXT.__chain_starts: 0x2c
   __DATA._rtk_boot: 0x3000
Functions:
~ sub_1069084 : 332 -> 336
~ sub_106d95c -> sub_106d960 : 112 -> 116
~ sub_106f17c -> sub_106f184 : 120 -> 124
~ sub_1089084 -> sub_1089090 : 5296 -> 5288
CStrings:
+ "01:11:35"
+ "01:18:55"
+ "AppleSPUFirmware-2444.80.2~35"
+ "Dec  2 2026"
- "15:49:02"
- "15:54:17"
- "AppleSPUFirmware-2444.60.12~459"
- "Nov 14 2026"
```
