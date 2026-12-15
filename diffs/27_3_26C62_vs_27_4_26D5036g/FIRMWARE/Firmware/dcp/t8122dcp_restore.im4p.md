## t8122dcp_restore.im4p

> `Firmware/dcp/t8122dcp_restore.im4p`

### Sections with Same Size but Changed Content

- `__TEXT.__chain_starts`
- `__DATA.__data`
- `__DATA._rtk_patchbay`
- `__DATA._rtk_power`
- `__DATA.__mod_init_func`
- `__DATA._afk_sys_objt`
- `__DATA._rtk_data_uuid`

```diff

-  __TEXT.__text: 0x302860
-  __TEXT.__const: 0x3b8940
+  __TEXT.__text: 0x3039a8
+  __TEXT.__const: 0x3b8990
   __TEXT.__chain_starts: 0x34
-  __TEXT.__cstring: 0x39f92
+  __TEXT.__cstring: 0x3a2d9
   __TEXT.__lcxx_override: 0x24
   __TEXT.__init_offsets: 0x0
-  __DATA.__const: 0x3af88
+  __DATA.__const: 0x3b0c8
   __DATA.__data: 0x133a38
   __DATA._rtk_patchbay: 0x75a
   __DATA._rtk_tunables: 0x5b0

   __DATA._afk_sys_objt: 0xcc0
   __DATA._rtk_heap: 0x30000
   __DATA._rtk_threads: 0x0
-  __DATA.__zerofill: 0x2c040
+  __DATA.__zerofill: 0x2c0c8
   __DATA.__afk_obj_num: 0x210
   __DATA._rtk_data_uuid: 0x40
   __DATA._rtk_mtab: 0x810
   __DATA.__constructor: 0x8
   __DATA.__gxf_data: 0x10
-  __OS_LOG.__string: 0x2570c
-  Functions: 7481
+  __OS_LOG.__string: 0x25abd
+  Functions: 7493
   Symbols:   0
-  CStrings:  9111
+  CStrings:  9147
 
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
