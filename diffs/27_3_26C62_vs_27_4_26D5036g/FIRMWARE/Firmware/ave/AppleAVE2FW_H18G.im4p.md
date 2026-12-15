## AppleAVE2FW_H18G.im4p

> `Firmware/ave/AppleAVE2FW_H18G.im4p`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__DATA._rtk_patchbay`
- `__DATA.__data`
- `__DATA._rtk_mtab`
- `__DATA.__const`
- `__DATA.__mod_init_func`

```diff

-  __TEXT.__text: 0x119e24
+  __TEXT.__text: 0x119ea4
   __TEXT.__const: 0x17ec8
-  __TEXT.__cstring: 0x1a604
+  __TEXT.__cstring: 0x1a63e
   __TEXT.__init_offsets: 0x0
   __TEXT.__chain_starts: 0x1c
   __DATA._rtk_patchbay: 0x21a

   __DATA.__zerofill: 0xc68e0
   Functions: 1327
   Symbols:   1807
-  CStrings:  2958
+  CStrings:  2959
 
Functions:
~ __ZN11RateControl21estimateTranscodeBitsER10FrameStats : 468 -> 556
~ _exp2f : 168 -> 176
~ _pow : 1184 -> 1216
CStrings:
+ "%s::%s:%d %p (%lld %lld) no CAVLC bits, ratio not updated"
+ "9013.60.1"
- "9013.59.1"
```
