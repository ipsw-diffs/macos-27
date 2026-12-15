## AppleAVE2FW_H13G.im4p

> `Firmware/ave/AppleAVE2FW_H13G.im4p`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__DATA._rtk_patchbay`
- `__DATA.__data`
- `__DATA._rtk_mtab`
- `__DATA.__const`

```diff

-  __TEXT.__text: 0xe0928
+  __TEXT.__text: 0xe0988
   __TEXT.__const: 0x1eef4
-  __TEXT.__cstring: 0x14f7c
+  __TEXT.__cstring: 0x14fb6
   __TEXT.__init_offsets: 0x0
   __TEXT.__chain_starts: 0x18
   __DATA._rtk_patchbay: 0x211

   __DATA.__zerofill: 0xc67e0
   Functions: 1086
   Symbols:   1495
-  CStrings:  2369
+  CStrings:  2370
 
Functions:
~ __ZN11RateControl21estimateTranscodeBitsER10FrameStats : 468 -> 556
~ _exp2f : 168 -> 176
CStrings:
+ "%s::%s:%d %p (%lld %lld) no CAVLC bits, ratio not updated"
+ "9013.60.1"
- "9013.59.1"
```
