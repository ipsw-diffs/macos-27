## kernel.release.t8140

> `/System/Library/Kernels/kernel.release.t8140`

### Sections with Same Size but Changed Content

- `__TEXT.__copyio_vectors`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__hib_const`
- `__DATA_CONST.__const`
- `__DATA_CONST.__assert`
- `__DATA_CONST.__kalloc_var`
- `__DATA_CONST.__exclaves_bt`
- `__DATA_CONST.__mod_init_func`
- `__DATA_CONST.__auth_ptr`
- `__KDP.__text`
- `__KLDDATA.__const`
- `__KLDDATA.__mod_init_func`
- `__KLDDATA.__mod_term_func`
- `__DATA.__data`
- `__HIBDATA.__data`
- `__BOOTDATA.__static_if`
- `__BOOTDATA.__init`
- `__BOOTDATA.__init_entry_set`
- `__BOOTDATA.__static_ifinit`
- `__LINKINFO.__symbolsets`

```diff

-13432.61.2.0.0
-  __TEXT.__const: 0x39060
+13432.80.42.0.0
+  __TEXT.__const: 0x39070
   __TEXT.__copyio_vectors: 0x150
-  __TEXT.__cstring: 0xb6105
-  __TEXT.__os_log: 0x43212
+  __TEXT.__cstring: 0xb61d8
+  __TEXT.__os_log: 0x43295
   __TEXT.__eh_frame: 0x7e0
   __DATA_CONST.__hib_const: 0x310
   __DATA_CONST.__sdt_cstring: 0x741a
-  __DATA_CONST.__sdt: 0xed48
-  __DATA_CONST.__kalloc_type: 0x18580
+  __DATA_CONST.__sdt: 0xed60
+  __DATA_CONST.__kalloc_type: 0x184c0
   __DATA_CONST.__const: 0x138f00
   __DATA_CONST.__assert: 0x120c
   __DATA_CONST.__kalloc_var: 0x8750
   __DATA_CONST.__exclaves_bt: 0xc0
-  __DATA_CONST.__kern_brk_desc: 0x60
+  __DATA_CONST.__kern_brk_desc: 0x78
   __DATA_CONST.__mod_init_func: 0x2e0
   __DATA_CONST.__auth_ptr: 0x10
   __DATA_SPTM.__const: 0x74000
   __TEXT_EXEC.__exc: 0x1000
-  __TEXT_EXEC.__text: 0x9f4efc
+  __TEXT_EXEC.__text: 0x9f5f10
   __TEXT_EXEC.__hib_text: 0x19cc
   __TEXT_EXEC.__commpage_text: 0x334
   __TEXT_BOOT_EXEC.__bootcode: 0x6b04

   __DATA.__lock_grp: 0x17f18
   __DATA.__percpu: 0x78b0
   __DATA.__common: 0x8c940
-  __DATA.__bss: 0xade18
+  __DATA.__bss: 0xade28
   __HIBDATA.__data: 0x31
   __HIBDATA.__bss: 0x670
   __HIBDATA.__common: 0x108

   __PLK_LLVM_COV.__llvm_covmap: 0x0
   __PLK_LINKEDIT.__data: 0x0
   __LINKINFO.__symbolsets: 0x50a14
-  __CTF.__ctf: 0x1078be
-  Functions: 23850
+  __CTF.__ctf: 0x107aac
+  Functions: 23857
   Symbols:   6956
-  CStrings:  26935
+  CStrings:  26940
 
CStrings:
+ "%s: IP total length %u < header length %u"
+ "%s: truncated DHCP packet, UDP length %u < %zu"
+ "DK: %s-0x%qx::Create(%s-0x%qx): ignoring bundleID %s, check-in token has %s\n"
+ "Only %d of the %d sub-upls within the Vector UPL are already mapped @%s:%d"
+ "com.apple.private.enable-coredump-on-panic-seed-privacy-approved"
+ "com.apple.private.network.pfkey"
+ "v1112@?0{exclaveindicatorcontroller_sensorrequestmetrics_s=QQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQ}8"
- "Only %d of the %d sub-upls within the Vector UPL are alread mapped @%s:%d"
- "v832@?0{exclaveindicatorcontroller_sensorrequestmetrics_s=QQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQ}8"
```
