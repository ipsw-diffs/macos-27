## kernel.release.t6000

> `/System/Library/Kernels/kernel.release.t6000`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__hib_const`
- `__DATA_CONST.__const`
- `__DATA_CONST.__assert`
- `__DATA_CONST.__kalloc_var`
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
+13432.80.42.0.0
   __TEXT.__const: 0x37d30
   __TEXT.__copyio_vectors: 0x150
-  __TEXT.__cstring: 0xa6b62
-  __TEXT.__os_log: 0x42fb4
+  __TEXT.__cstring: 0xa6c11
+  __TEXT.__os_log: 0x43037
   __TEXT.__eh_frame: 0x7e0
   __DATA_CONST.__hib_const: 0x310
   __DATA_CONST.__sdt_cstring: 0x741a
-  __DATA_CONST.__sdt: 0xed48
-  __DATA_CONST.__kalloc_type: 0x17dc0
+  __DATA_CONST.__sdt: 0xed60
+  __DATA_CONST.__kalloc_type: 0x17d00
   __DATA_CONST.__const: 0x131038
   __DATA_CONST.__assert: 0xfc8
   __DATA_CONST.__kalloc_var: 0x7ee0
-  __DATA_CONST.__kern_brk_desc: 0x60
+  __DATA_CONST.__kern_brk_desc: 0x78
   __DATA_CONST.__mod_init_func: 0x2d8
   __DATA_CONST.__auth_ptr: 0x10
   __DATA_SPTM.__const: 0x74000
   __TEXT_EXEC.__exc: 0x1000
-  __TEXT_EXEC.__text: 0x9c8e00
+  __TEXT_EXEC.__text: 0x9c9c48
   __TEXT_EXEC.__hib_text: 0x19a0
   __TEXT_EXEC.__commpage_text: 0x334
   __TEXT_BOOT_EXEC.__bootcode: 0x6b74

   __PLK_LLVM_COV.__llvm_covmap: 0x0
   __PLK_LINKEDIT.__data: 0x0
   __LINKINFO.__symbolsets: 0x50a14
-  __CTF.__ctf: 0x10e670
-  Functions: 23010
+  __CTF.__ctf: 0x10e690
+  Functions: 23016
   Symbols:   6956
-  CStrings:  26102
+  CStrings:  26107
 
CStrings:
+ "%s: IP total length %u < header length %u"
+ "%s: truncated DHCP packet, UDP length %u < %zu"
+ "DK: %s-0x%qx::Create(%s-0x%qx): ignoring bundleID %s, check-in token has %s\n"
+ "Only %d of the %d sub-upls within the Vector UPL are already mapped @%s:%d"
+ "com.apple.private.enable-coredump-on-panic-seed-privacy-approved"
+ "com.apple.private.network.pfkey"
- "Only %d of the %d sub-upls within the Vector UPL are alread mapped @%s:%d"
```
