## IOMFB_FDR_Loader

> `/usr/bin/IOMFB_FDR_Loader`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`

```diff

-700.51.12.7.0
-  __TEXT.__text: 0x344f4
-  __TEXT.__auth_stubs: 0x700
-  __TEXT.__gcc_except_tab: 0x3e8
+700.52.2.2.0
+  __TEXT.__text: 0x34b40
+  __TEXT.__auth_stubs: 0x720
+  __TEXT.__gcc_except_tab: 0x4cc
   __TEXT.__const: 0x1c00
-  __TEXT.__cstring: 0x8e2c
-  __TEXT.__unwind_info: 0x810
-  __DATA_CONST.__const: 0x10b0
+  __TEXT.__cstring: 0x906f
+  __TEXT.__unwind_info: 0x890
+  __DATA_CONST.__const: 0x10e0
   __DATA_CONST.__cfstring: 0x4a0
-  __DATA_CONST.__auth_got: 0x388
+  __DATA_CONST.__auth_got: 0x398
   __DATA_CONST.__got: 0xc8
   __DATA_CONST.__auth_ptr: 0x8
   __DATA.__common: 0x1c0c0

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
-  Functions: 531
-  Symbols:   143
-  CStrings:  996
+  Functions: 541
+  Symbols:   145
+  CStrings:  1009
 
Symbols:
+ _mmap
+ _munmap
CStrings:
+ "%s: unsupported LLC clut_version %u lut_version %u"
+ "Parser e: cannot allocate IOMFBACSSALSRescaleV1"
+ "Parser e: cannot allocate IOMFBACSSALSRescaleV1\n"
+ "Parser e: cannot allocate IOMFBALSSEMConfig"
+ "Parser e: cannot allocate IOMFBALSSEMConfig\n"
+ "Parser e: failed to allocate aligned ELVS LUT copy temperature %d"
+ "Parser e: failed to allocate aligned IRDC device data copy"
+ "Parser e: failed to allocate aligned IRDC vendor data copy"
+ "Parser e: failed to allocate aligned PTUC TLS LUT copy brightness %d"
+ "Parser e: failed to allocate aligned PTUC TLS RR LUT copy dbv_nits=%d"
+ "Parser e: failed to set IRDC data"
+ "Parser e: failed to set PTUC TLS RR LUT dbv_nits=%d"
+ "llc_dnit_ptr"
+ "llc_node_sampling_ptr"
+ "llc_set_table_ptr"
+ "llc_set_table_size"
- "Parser e: failed to set IRDC data "
- "Parser e: failed to set IRDC data \n"
- "Parser e: failed to set PTUC TLS RR LUT dbv_nits=%d, attempt %u/%u\n"
```
