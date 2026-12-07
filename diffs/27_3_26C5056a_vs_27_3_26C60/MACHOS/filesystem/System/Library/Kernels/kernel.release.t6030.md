## kernel.release.t6030

> `/System/Library/Kernels/kernel.release.t6030`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__hib_const`
- `__DATA_CONST.__sdt`
- `__DATA_CONST.__kalloc_type`
- `__DATA_CONST.__const`
- `__DATA_CONST.__assert`
- `__DATA_CONST.__kalloc_var`
- `__DATA_CONST.__mod_init_func`
- `__DATA_CONST.__auth_ptr`
- `__KDP.__text`
- `__DATA.__data`
- `__BOOTDATA.__static_if`
- `__BOOTDATA.__init`
- `__BOOTDATA.__init_entry_set`

```diff

 13432.61.2.0.0
   __TEXT.__const: 0x37d60
   __TEXT.__copyio_vectors: 0x150
-  __TEXT.__cstring: 0xa82eb
+  __TEXT.__cstring: 0xa82aa
   __TEXT.__os_log: 0x42fb4
   __TEXT.__eh_frame: 0x7e0
   __DATA_CONST.__hib_const: 0x310

   __DATA_CONST.__const: 0x130b90
   __DATA_CONST.__assert: 0xfc8
   __DATA_CONST.__kalloc_var: 0x7ee0
-  __DATA_CONST.__kern_brk_desc: 0x78
+  __DATA_CONST.__kern_brk_desc: 0x60
   __DATA_CONST.__mod_init_func: 0x2d8
   __DATA_CONST.__auth_ptr: 0x10
   __DATA_SPTM.__const: 0x74000
   __TEXT_EXEC.__exc: 0x1000
-  __TEXT_EXEC.__text: 0x9afaac
+  __TEXT_EXEC.__text: 0x9af990
   __TEXT_EXEC.__hib_text: 0x19c8
   __TEXT_EXEC.__commpage_text: 0x334
   __TEXT_BOOT_EXEC.__bootcode: 0x6ae0

   __DATA.__lock_grp: 0x17620
   __DATA.__percpu: 0x78d0
   __DATA.__common: 0x8d200
-  __DATA.__bss: 0x4b8c8
+  __DATA.__bss: 0x4b8b8
   __HIBDATA.__data: 0x31
   __HIBDATA.__bss: 0x670
   __HIBDATA.__common: 0x108

   __PLK_LLVM_COV.__llvm_covmap: 0x0
   __PLK_LINKEDIT.__data: 0x0
   __LINKINFO.__symbolsets: 0x50a14
-  __CTF.__ctf: 0x10a376
-  Functions: 23042
+  __CTF.__ctf: 0x10a375
+  Functions: 23041
   Symbols:   6956
-  CStrings:  26242
+  CStrings:  26241
 
CStrings:
- "com.apple.private.enable-coredump-on-panic-seed-privacy-approved"
```
