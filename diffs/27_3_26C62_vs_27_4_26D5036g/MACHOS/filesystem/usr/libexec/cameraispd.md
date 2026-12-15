## cameraispd

> `/usr/libexec/cameraispd`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__objc_methlist`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`

```diff

-20.203.1.0.0
-  __TEXT.__text: 0x8e178
+20.306.0.0.0
+  __TEXT.__text: 0x8e5ec
   __TEXT.__auth_stubs: 0x1910
   __TEXT.__objc_stubs: 0xa80
   __TEXT.__init_offsets: 0x1c
   __TEXT.__objc_methlist: 0x334
-  __TEXT.__cstring: 0x6978
-  __TEXT.__const: 0x20160
-  __TEXT.__gcc_except_tab: 0x1044
-  __TEXT.__oslogstring: 0x4bc7
+  __TEXT.__cstring: 0x699c
+  __TEXT.__const: 0x20170
+  __TEXT.__gcc_except_tab: 0x1064
+  __TEXT.__oslogstring: 0x4d47
   __TEXT.__objc_methname: 0xabb
   __TEXT.__objc_classname: 0xa0
   __TEXT.__objc_methtype: 0x615
-  __TEXT.__unwind_info: 0x1868
+  __TEXT.__unwind_info: 0x1878
   __DATA_CONST.__const: 0x8b48
   __DATA_CONST.__cfstring: 0x28a0
   __DATA_CONST.__objc_classlist: 0x18

   __DATA_CONST.__objc_intobj: 0x18
   __DATA_CONST.__auth_got: 0xc98
   __DATA_CONST.__got: 0x1450
-  __DATA_CONST.__auth_ptr: 0x40
+  __DATA_CONST.__auth_ptr: 0x48
   __DATA.__objc_const: 0x5c8
   __DATA.__objc_selrefs: 0x3d0
   __DATA.__objc_ivar: 0x14
   __DATA.__objc_data: 0xf0
-  __DATA.__data: 0x5ad5c0
+  __DATA.__data: 0x5ad5c8
   __DATA.__bss: 0x1850
   __DATA.__common: 0x18
   - /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate

   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 1396
+  Functions: 1397
   Symbols:   1072
-  CStrings:  1595
+  CStrings:  1598
 
CStrings:
+ "%s - SNR inputs not populated, not reporting SNR sensorID=0x%x out=%ux%u raw=%ux%u NPix=%u sensorDGain=0x%x convGain=%f\n"
+ "%s - non-finite SNR=%f normalizedSNR=%f sensorID=0x%x out=%ux%u raw=%ux%u NPix=%u binned=%d aeAvg=%u aeAGC=0x%x ispDGain=0x%x sensorDGain=0x%x ev0Ratio=0x%x exposureTime=%f convGain=%f readNoise1x=%f readNoise8x=%f isoBase=%u dnPerLuxSec=%f rangeExpGain=0x%x S=%f N=%f Sg=%f\n"
+ "%s: CloseInterfaceToSavageCam without a matching open\n"
+ "20.306"
+ "CalculateAdditionalMetadataParameters"
- "20.203.1"
- "ISP still in use by another session; keeping shared interface open\n"
```
