## kernel.release.vmapple

> `/System/Library/Kernels/kernel.release.vmapple`

### Sections with Same Size but Changed Content

- `__TEXT.__copyio_vectors`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__assert`
- `__DATA_CONST.__kalloc_var`
- `__DATA_CONST.__mod_init_func`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__data`
- `__BOOTDATA.__static_if`
- `__BOOTDATA.__init`
- `__BOOTDATA.__init_entry_set`
- `__BOOTDATA.__static_ifinit`
- `__LINKINFO.__symbolsets`

```diff

-13432.61.2.0.0
-  __TEXT.__const: 0x37820
+13432.80.42.0.0
+  __TEXT.__const: 0x37830
   __TEXT.__copyio_vectors: 0x150
-  __TEXT.__cstring: 0x9f215
-  __TEXT.__os_log: 0x42c47
+  __TEXT.__cstring: 0x9f2c4
+  __TEXT.__os_log: 0x42cca
   __TEXT.__thread_starts: 0x0
   __TEXT.__eh_frame: 0x6b0
   __DATA_CONST.__hib_const: 0x120
   __DATA_CONST.__const: 0x1a2a48
   __DATA_CONST.__sdt_cstring: 0x73b8
-  __DATA_CONST.__sdt: 0xed18
-  __DATA_CONST.__kalloc_type: 0x17b40
+  __DATA_CONST.__sdt: 0xed30
+  __DATA_CONST.__kalloc_type: 0x17a80
   __DATA_CONST.__assert: 0xf78
   __DATA_CONST.__kalloc_var: 0x7da0
-  __DATA_CONST.__kern_brk_desc: 0x60
+  __DATA_CONST.__kern_brk_desc: 0x78
   __DATA_CONST.__mod_init_func: 0x2d0
   __DATA_CONST.__auth_ptr: 0x10
   __TEXT_EXEC.__exc: 0x1000
-  __TEXT_EXEC.__text: 0x994d40
+  __TEXT_EXEC.__text: 0x9958e8
   __TEXT_EXEC.__hib_text: 0x10b8
   __TEXT_EXEC.__commpage_text: 0x334
   __KLD.__text: 0xb118

   __DATA.__lock_grp: 0x16430
   __DATA.__percpu: 0x39d0
   __DATA.__common: 0x8a2c0
-  __DATA.__bss: 0x4c470
+  __DATA.__bss: 0x4c480
   __BOOTDATA.__data: 0x18000
   __BOOTDATA.__static_if: 0xd80
   __BOOTDATA.__init: 0x17dd8

   __PLK_LLVM_COV.__llvm_covmap: 0x0
   __PLK_LINKEDIT.__data: 0x0
   __LINKINFO.__symbolsets: 0x50567
-  __CTF.__ctf: 0xfe50b
-  Functions: 22256
+  __CTF.__ctf: 0xfe554
+  Functions: 22262
   Symbols:   6934
-  CStrings:  25394
+  CStrings:  25399
 
CStrings:
+ "%s: IP total length %u < header length %u"
+ "%s: truncated DHCP packet, UDP length %u < %zu"
+ "DK: %s-0x%qx::Create(%s-0x%qx): ignoring bundleID %s, check-in token has %s\n"
+ "Only %d of the %d sub-upls within the Vector UPL are already mapped @%s:%d"
+ "com.apple.private.enable-coredump-on-panic-seed-privacy-approved"
+ "com.apple.private.network.pfkey"
- "Only %d of the %d sub-upls within the Vector UPL are alread mapped @%s:%d"
```
