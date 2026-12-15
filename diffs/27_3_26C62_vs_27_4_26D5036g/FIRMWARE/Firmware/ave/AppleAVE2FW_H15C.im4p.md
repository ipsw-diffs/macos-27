## AppleAVE2FW_H15C.im4p

> `Firmware/ave/AppleAVE2FW_H15C.im4p`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__DATA._rtk_patchbay`
- `__DATA.__data`
- `__DATA._rtk_mtab`
- `__DATA.__const`

```diff

-  __TEXT.__text: 0x113488
+  __TEXT.__text: 0x113ca8
   __TEXT.__const: 0x26254
-  __TEXT.__cstring: 0x1809e
+  __TEXT.__cstring: 0x180f1
   __TEXT.__init_offsets: 0x0
   __TEXT.__chain_starts: 0x18
   __DATA._rtk_patchbay: 0x211

   __DATA.__zerofill: 0xd3720
   Functions: 1230
   Symbols:   1717
-  CStrings:  2725
+  CStrings:  2727
 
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
