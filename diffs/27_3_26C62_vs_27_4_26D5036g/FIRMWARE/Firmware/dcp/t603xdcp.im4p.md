## t603xdcp.im4p

> `Firmware/dcp/t603xdcp.im4p`

### Sections with Same Size but Changed Content

- `__TEXT.__chain_starts`
- `__DATA.__data`
- `__DATA._rtk_patchbay`
- `__DATA._rtk_power`
- `__DATA.__mod_init_func`
- `__DATA._afk_sys_objt`
- `__DATA._rtk_data_uuid`

```diff

-  __TEXT.__text: 0x2ef748
-  __TEXT.__const: 0x3ac56c
+  __TEXT.__text: 0x2ef9f0
+  __TEXT.__const: 0x3ac5bc
   __TEXT.__chain_starts: 0x30
-  __TEXT.__cstring: 0x38fe6
+  __TEXT.__cstring: 0x3904c
   __TEXT.__lcxx_override: 0x24
   __TEXT.__init_offsets: 0x0
-  __DATA.__const: 0x383f8
+  __DATA.__const: 0x38418
   __DATA.__data: 0x11f558
   __DATA._rtk_patchbay: 0x75a
   __DATA._rtk_tunables: 0x5b0

   __DATA._afk_sys_objt: 0xbe0
   __DATA._rtk_heap: 0x30000
   __DATA._rtk_threads: 0x0
-  __DATA.__zerofill: 0x319c8
+  __DATA.__zerofill: 0x319e0
   __DATA.__afk_obj_num: 0x210
   __DATA._rtk_data_uuid: 0x40
   __DATA._rtk_mtab: 0x580
   __DATA.__constructor: 0x8
   __DATA.__gxf_data: 0x10
-  __OS_LOG.__string: 0x24288
-  Functions: 7258
+  __OS_LOG.__string: 0x2430d
+  Functions: 7261
   Symbols:   0
-  CStrings:  8919
+  CStrings:  8925
 
CStrings:
+ " [AppleDCPDPTXController.cpp::%d] DCPAV[%d] %s::%s MSA_TRANS_MODE (VSYNC-edge MSA transmission) %s"
+ "DualPipeFrameInfoMode"
+ "MSA_TRANS_MODE (VSYNC-edge MSA transmission) %s"
+ "Parser e: failed to set IRDC data"
+ "Parser e: failed to set PTUC TLS RR LUT dbv_nits=%d"
+ "[AFK][CB] TurnOffNits * 1000 = %d"
+ "[CB] TurnOffNits * 1000 = %d"
+ "iomfb_RuntimeProperty_dualPipeFrameInfoMode"
+ "turnOffNits"
- "Parser e: failed to set IRDC data \n"
- "Parser e: failed to set PTUC TLS RR LUT dbv_nits=%d, attempt %u/%u\n"
- "iomfb_bics_daemon_start_fail_panic"
```
