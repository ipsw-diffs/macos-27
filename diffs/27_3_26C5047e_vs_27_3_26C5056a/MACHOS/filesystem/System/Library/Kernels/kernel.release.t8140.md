## kernel.release.t8140

> `/System/Library/Kernels/kernel.release.t8140`

### Sections with Same Size but Changed Content

- `__TEXT.__copyio_vectors`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__hib_const`
- `__DATA_CONST.__sdt`
- `__DATA_CONST.__kalloc_type`
- `__DATA_CONST.__const`
- `__DATA_CONST.__assert`
- `__DATA_CONST.__kalloc_var`
- `__DATA_CONST.__exclaves_bt`
- `__DATA_CONST.__kern_brk_desc`
- `__DATA_CONST.__mod_init_func`
- `__DATA_CONST.__auth_ptr`
- `__KDP.__text`
- `__KLDDATA.__const`
- `__DATA.__data`
- `__BOOTDATA.__static_if`
- `__BOOTDATA.__init`
- `__BOOTDATA.__init_entry_set`

```diff

-13432.60.70.0.3
-  __TEXT.__const: 0x39070
+13432.61.2.0.0
+  __TEXT.__const: 0x39060
   __TEXT.__copyio_vectors: 0x150
   __TEXT.__cstring: 0xb6146
   __TEXT.__os_log: 0x43212

   __DATA_CONST.__auth_ptr: 0x10
   __DATA_SPTM.__const: 0x74000
   __TEXT_EXEC.__exc: 0x1000
-  __TEXT_EXEC.__text: 0x9f4f4c
+  __TEXT_EXEC.__text: 0x9f4fec
   __TEXT_EXEC.__hib_text: 0x19cc
   __TEXT_EXEC.__commpage_text: 0x334
   __TEXT_BOOT_EXEC.__bootcode: 0x6b04

   __PLK_LLVM_COV.__llvm_covmap: 0x0
   __PLK_LINKEDIT.__data: 0x0
   __LINKINFO.__symbolsets: 0x50a14
-  __CTF.__ctf: 0x1078ae
+  __CTF.__ctf: 0x1078bc
   Functions: 23851
   Symbols:   6956
   CStrings:  26936
Functions:
~ sub_fffffe0007394928 : 324 -> 360
~ sub_fffffe00073954b0 -> sub_fffffe00073954d4 : 324 -> 360
~ sub_fffffe00073977dc -> sub_fffffe0007397824 : 324 -> 360
~ sub_fffffe00073a62a4 -> sub_fffffe00073a6310 : 324 -> 360
~ sub_fffffe0007487ad0 -> sub_fffffe0007487b60 : 3024 -> 3040
~ sub_fffffe0007d1bc28 -> sub_fffffe0007d1bcc8 : 984 -> 824
```
