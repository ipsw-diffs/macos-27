## AppleAVE2FW_H13C.im4p

> `Firmware/ave/AppleAVE2FW_H13C.im4p`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__DATA._rtk_patchbay`
- `__DATA.__data`
- `__DATA._rtk_mtab`
- `__DATA.__const`

```diff

-  __TEXT.__text: 0x10070c
+  __TEXT.__text: 0x100f2c
   __TEXT.__const: 0x22d44
-  __TEXT.__cstring: 0x168d0
+  __TEXT.__cstring: 0x16923
   __TEXT.__init_offsets: 0x0
   __TEXT.__chain_starts: 0x18
   __DATA._rtk_patchbay: 0x211

   __DATA.__zerofill: 0xd2ee0
   Functions: 1164
   Symbols:   1624
-  CStrings:  2562
+  CStrings:  2564
 
Functions:
~ __ZN11RateControl21estimateTranscodeBitsER10FrameStats : 468 -> 556
~ __ZN17CMultiPassControl32CollectMultiPassStats_MCPUs_HEVCEP13sCommonParamsjjjjPv : 3432 -> 5188
~ __ZN17CMultiPassControl31CollectMultiPassStats_MCPUs_AVCEP13sCommonParamsjjPv : 2792 -> 3028
CStrings:
+ "%s::%s:%d %p (%lld %lld) no CAVLC bits, ratio not updated"
+ "9013.60.1"
+ "CoreNum<=AVE_SVE_MAX_NUM"
- "9013.59.1"
```
