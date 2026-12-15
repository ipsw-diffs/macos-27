## ipad14dcp_restore.im4p

> `Firmware/dcp/ipad14dcp_restore.im4p`

### Sections with Same Size but Changed Content

- `__TEXT.__chain_starts`
- `__DATA.__data`
- `__DATA._rtk_patchbay`
- `__DATA._rtk_power`
- `__DATA.__mod_init_func`
- `__DATA._afk_sys_objt`
- `__DATA._rtk_data_uuid`

```diff

-  __TEXT.__text: 0x3041d8
-  __TEXT.__const: 0x3cb7e0
+  __TEXT.__text: 0x305320
+  __TEXT.__const: 0x3cb830
   __TEXT.__chain_starts: 0x2c
-  __TEXT.__cstring: 0x38c30
+  __TEXT.__cstring: 0x38f77
   __TEXT.__lcxx_override: 0x24
   __TEXT.__init_offsets: 0x0
-  __DATA.__const: 0x38560
+  __DATA.__const: 0x386a0
   __DATA.__data: 0x14c8d4
   __DATA._rtk_patchbay: 0x75a
   __DATA._rtk_tunables: 0x5b0

   __DATA._afk_sys_objt: 0xc60
   __DATA._rtk_heap: 0x30000
   __DATA._rtk_threads: 0x0
-  __DATA.__zerofill: 0x2c160
+  __DATA.__zerofill: 0x2c1d8
   __DATA.__afk_obj_num: 0x210
   __DATA._rtk_data_uuid: 0x40
   __DATA._rtk_mtab: 0x6c0
   __DATA.__constructor: 0x8
   __DATA.__gxf_data: 0x10
-  __OS_LOG.__string: 0x2398e
-  Functions: 7339
+  __OS_LOG.__string: 0x23d3f
+  Functions: 7352
   Symbols:   0
-  CStrings:  8823
+  CStrings:  8859
 
CStrings:
+ " [AppleDCPDPTXController.cpp::%d] DCPAV[%d] %s::%s MSA_TRANS_MODE (VSYNC-edge MSA transmission) %s"
+ "DualPipeFrameInfoMode"
+ "MSA_TRANS_MODE (VSYNC-edge MSA transmission) %s"
+ "Parser e: failed to set IRDC data"
+ "Parser e: failed to set PTUC TLS RR LUT dbv_nits=%d"
+ "[AFK][CB] Failed to create the required off time timer"
+ "[AFK][CB] Failed to extract \"required-off-time-us\""
+ "[AFK][CB] Failed to extract \"zero-dbv-is-off\""
+ "[AFK][CB] Failed to set \"required-off-time-us\", not a number"
+ "[AFK][CB] Failed to set \"zero-dbv-is-off\", not a number"
+ "[AFK][CB] Required off time = %u us"
+ "[AFK][CB] Required off time set to %u us"
+ "[AFK][CB] Required off time: failed to apply the held back DBV %u, %d"
+ "[AFK][CB] Required off time: failed to apply the held back enable"
+ "[AFK][CB] Required off time: holding DBV %u for another %llu us"
+ "[AFK][CB] Required off time: holding enable for another %llu us"
+ "[AFK][CB] Required off time: no timer, the held back request stays pending"
+ "[AFK][CB] TurnOffNits * 1000 = %d"
+ "[AFK][CB] Zero DBV is off = %d"
+ "[AFK][CB] Zero DBV is off = %d (default for the controller)"
+ "[AFK][CB] Zero DBV is off set to %d"
+ "[CB] Failed to create the required off time timer"
+ "[CB] Failed to extract \"required-off-time-us\""
+ "[CB] Failed to extract \"zero-dbv-is-off\""
+ "[CB] Failed to set \"required-off-time-us\", not a number"
+ "[CB] Failed to set \"zero-dbv-is-off\", not a number"
+ "[CB] Required off time = %u us"
+ "[CB] Required off time set to %u us"
+ "[CB] Required off time: failed to apply the held back DBV %u, %d"
+ "[CB] Required off time: failed to apply the held back enable"
+ "[CB] Required off time: holding DBV %u for another %llu us"
+ "[CB] Required off time: holding enable for another %llu us"
+ "[CB] Required off time: no timer, the held back request stays pending"
+ "[CB] TurnOffNits * 1000 = %d"
+ "[CB] Zero DBV is off = %d"
+ "[CB] Zero DBV is off = %d (default for the controller)"
+ "[CB] Zero DBV is off set to %d"
+ "iomfb_RuntimeProperty_dualPipeFrameInfoMode"
+ "turnOffNits"
- "Parser e: failed to set IRDC data \n"
- "Parser e: failed to set PTUC TLS RR LUT dbv_nits=%d, attempt %u/%u\n"
- "iomfb_bics_daemon_start_fail_panic"
```
