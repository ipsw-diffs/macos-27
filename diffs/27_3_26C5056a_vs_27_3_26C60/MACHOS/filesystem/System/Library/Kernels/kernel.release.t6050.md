## kernel.release.t6050

> `/System/Library/Kernels/kernel.release.t6050`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__hib_const`
- `__DATA_CONST.__sdt`
- `__DATA_CONST.__kalloc_type`
- `__DATA_CONST.__const`
- `__DATA_CONST.__assert`
- `__DATA_CONST.__kalloc_var`
- `__DATA_CONST.__exclaves_bt`
- `__DATA_CONST.__mod_init_func`
- `__DATA_CONST.__auth_ptr`
- `__KDP.__text`
- `__DATA.__data`
- `__BOOTDATA.__static_if`
- `__BOOTDATA.__init`
- `__BOOTDATA.__init_entry_set`

```diff

 13432.61.2.0.0
   __TEXT.__const: 0x39310
   __TEXT.__copyio_vectors: 0x340
-  __TEXT.__cstring: 0xb9000
+  __TEXT.__cstring: 0xb8fbf
   __TEXT.__os_log: 0x43692
   __TEXT.__eh_frame: 0x7e0
   __DATA_CONST.__hib_const: 0x310

   __DATA_CONST.__assert: 0x16a8
   __DATA_CONST.__kalloc_var: 0x8890
   __DATA_CONST.__exclaves_bt: 0xc0
-  __DATA_CONST.__kern_brk_desc: 0x78
+  __DATA_CONST.__kern_brk_desc: 0x60
   __DATA_CONST.__mod_init_func: 0x2e0
   __DATA_CONST.__auth_ptr: 0x10
   __DATA_SPTM.__const: 0x74000
   __TEXT_EXEC.__exc: 0x1000
-  __TEXT_EXEC.__text: 0xa0ccfc
+  __TEXT_EXEC.__text: 0xa0cb94
   __TEXT_EXEC.__hib_text: 0x19cc
   __TEXT_EXEC.__commpage_text: 0x334
   __TEXT_BOOT_EXEC.__bootcode: 0x6aec

   __DATA.__lock_grp: 0x17f18
   __DATA.__percpu: 0x8730
   __DATA.__common: 0xb3ca0
-  __DATA.__bss: 0xaef88
+  __DATA.__bss: 0xaef78
   __HIBDATA.__data: 0x41
   __HIBDATA.__bss: 0x670
   __HIBDATA.__common: 0x108

   __PLK_LLVM_COV.__llvm_covmap: 0x0
   __PLK_LINKEDIT.__data: 0x0
   __LINKINFO.__symbolsets: 0x50a14
-  __CTF.__ctf: 0x106120
-  Functions: 23991
+  __CTF.__ctf: 0x10611e
+  Functions: 23990
   Symbols:   6956
-  CStrings:  27265
+  CStrings:  27264
 
CStrings:
- "com.apple.private.enable-coredump-on-panic-seed-privacy-approved"
```
