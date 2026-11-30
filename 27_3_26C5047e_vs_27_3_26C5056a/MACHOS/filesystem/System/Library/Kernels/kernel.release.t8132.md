## kernel.release.t8132

> `/System/Library/Kernels/kernel.release.t8132`

### Sections with Same Size but Changed Content

- `__TEXT.__copyio_vectors`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__hib_const`
- `__DATA_CONST.__sdt`
- `__DATA_CONST.__kalloc_type`
- `__DATA_CONST.__const`
- `__DATA_CONST.__assert`
- `__DATA_CONST.__kalloc_var`
- `__DATA_CONST.__kern_brk_desc`
- `__DATA_CONST.__mod_init_func`
- `__DATA_CONST.__auth_ptr`
- `__KDP.__text`
- `__DATA.__data`
- `__BOOTDATA.__static_if`
- `__BOOTDATA.__init`
- `__BOOTDATA.__init_entry_set`

```diff

-13432.60.70.0.3
-  __TEXT.__const: 0x37d70
+13432.61.2.0.0
+  __TEXT.__const: 0x37d60
   __TEXT.__copyio_vectors: 0x150
   __TEXT.__cstring: 0xa8566
   __TEXT.__os_log: 0x42fb4

   __DATA_CONST.__auth_ptr: 0x10
   __DATA_SPTM.__const: 0x74000
   __TEXT_EXEC.__exc: 0x1000
-  __TEXT_EXEC.__text: 0x9b2d18
+  __TEXT_EXEC.__text: 0x9b2d28
   __TEXT_EXEC.__hib_text: 0x19cc
   __TEXT_EXEC.__commpage_text: 0x334
   __TEXT_BOOT_EXEC.__bootcode: 0x6b04

   __PLK_LLVM_COV.__llvm_covmap: 0x0
   __PLK_LINKEDIT.__data: 0x0
   __LINKINFO.__symbolsets: 0x50a14
-  __CTF.__ctf: 0x10a390
+  __CTF.__ctf: 0x10a38e
   Functions: 23053
   Symbols:   6956
   CStrings:  26281
Functions:
~ sub_fffffe0007439260 : 3024 -> 3040
~ sub_fffffe0007cbfcfc -> sub_fffffe0007cbfd0c : 36 -> 52
~ sub_fffffe0007cc19e8 -> sub_fffffe0007cc1a08 : 9752 -> 9720
```
