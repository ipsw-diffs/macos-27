## kernel.release.vmapple

> `/System/Library/Kernels/kernel.release.vmapple`

### Sections with Same Size but Changed Content

- `__TEXT.__copyio_vectors`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__sdt`
- `__DATA_CONST.__kalloc_type`
- `__DATA_CONST.__assert`
- `__DATA_CONST.__kalloc_var`
- `__DATA_CONST.__kern_brk_desc`
- `__DATA_CONST.__mod_init_func`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__data`
- `__BOOTDATA.__static_if`
- `__BOOTDATA.__init`
- `__BOOTDATA.__init_entry_set`
- `__BOOTDATA.__static_ifinit`

```diff

-13432.60.70.0.3
-  __TEXT.__const: 0x37830
+13432.61.2.0.0
+  __TEXT.__const: 0x37820
   __TEXT.__copyio_vectors: 0x150
   __TEXT.__cstring: 0x9f256
   __TEXT.__os_log: 0x42c47

   __DATA_CONST.__mod_init_func: 0x2d0
   __DATA_CONST.__auth_ptr: 0x10
   __TEXT_EXEC.__exc: 0x1000
-  __TEXT_EXEC.__text: 0x994dcc
+  __TEXT_EXEC.__text: 0x994ddc
   __TEXT_EXEC.__hib_text: 0x10b8
   __TEXT_EXEC.__commpage_text: 0x334
   __KLD.__text: 0xb118

   __PLK_LLVM_COV.__llvm_covmap: 0x0
   __PLK_LINKEDIT.__data: 0x0
   __LINKINFO.__symbolsets: 0x50567
-  __CTF.__ctf: 0xfe50d
+  __CTF.__ctf: 0xfe50e
   Functions: 22257
   Symbols:   6934
   CStrings:  25395
Functions:
~ sub_fffffe00074300c0 : 3056 -> 3072
~ sub_fffffe0007c98db0 -> sub_fffffe0007c98dc0 : 48 -> 32
```
