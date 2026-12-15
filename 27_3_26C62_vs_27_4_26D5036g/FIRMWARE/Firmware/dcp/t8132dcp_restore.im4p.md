## t8132dcp_restore.im4p

> `Firmware/dcp/t8132dcp_restore.im4p`

### Sections with Same Size but Changed Content

- `__TEXT.__chain_starts`
- `__DATA.__data`
- `__DATA._rtk_patchbay`
- `__DATA.__mod_init_func`
- `__DATA._afk_sys_objt`
- `__DATA._rtk_data_uuid`

```diff

-  __TEXT.__text: 0x388568
-  __TEXT.__const: 0x47caac
+  __TEXT.__text: 0x388944
+  __TEXT.__const: 0x47cb04
   __TEXT.__chain_starts: 0x3c
-  __TEXT.__cstring: 0x3e06a
+  __TEXT.__cstring: 0x3e0d0
   __TEXT.__lcxx_override: 0x24
   __TEXT.__init_offsets: 0x0
-  __DATA.__const: 0x5b528
+  __DATA.__const: 0x5b550
   __DATA.__data: 0x15c17c
   __DATA._rtk_patchbay: 0x75a
   __DATA._rtk_tunables: 0x6a0

   __DATA._afk_sys_objt: 0xc90
   __DATA._rtk_heap: 0x30000
   __DATA._rtk_threads: 0x0
-  __DATA.__zerofill: 0x6c718
+  __DATA.__zerofill: 0x6c740
   __DATA.__afk_obj_num: 0x210
   __DATA._rtk_data_uuid: 0x40
   __DATA._rtk_mtab: 0x828
   __DATA.__constructor: 0x8
   __DATA.__gxf_data: 0x10
-  __OS_LOG.__string: 0x257e3
-  Functions: 8216
+  __OS_LOG.__string: 0x25868
+  Functions: 8220
   Symbols:   0
-  CStrings:  9591
+  CStrings:  9597
 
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
