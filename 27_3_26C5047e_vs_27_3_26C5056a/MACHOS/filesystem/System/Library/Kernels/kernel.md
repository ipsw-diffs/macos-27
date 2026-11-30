## kernel

> `/System/Library/Kernels/kernel`

### Sections with Same Size but Changed Content

- `__TEXT.__eh_frame`
- `__DATA.__data`
- `__DATA_CONST.__const`
- `__DATA_CONST.__kalloc_type`
- `__DATA_CONST.__kalloc_var`
- `__DATA_CONST.__assert`
- `__DATA_CONST.__kern_brk_desc`
- `__DATA_CONST.__sdt`
- `__DATA_CONST.__mod_init_func`
- `__KLDDATA.__init`
- `__KLDDATA.__init_entry_set`
- `__KLDDATA.__static_ifinit`

```diff

-13432.60.70.0.3
-  __TEXT.__text: 0x913880
-  __TEXT.__const: 0x459a0
+13432.61.2.0.0
+  __TEXT.__text: 0x913810
+  __TEXT.__const: 0x45990
   __TEXT.__os_log: 0x4d2fb
   __TEXT.__cstring: 0xa4be1
   __TEXT.__eh_frame: 0x118

   __PRELINK_TEXT.__text: 0x0
   __PRELINK_INFO.__info: 0x0
   __LINKINFO.__symbolsets: 0x4e531
-  __CTF.__ctf: 0xd246a
+  __CTF.__ctf: 0xd2469
   Functions: 27225
   Symbols:   24480
   CStrings:  26250
Functions:
~ _kdp_init : 1552 -> 1488
~ _vm_map_copy_extract : 3600 -> 3632
~ sub_ffffff80008ea320 -> sub_ffffff80008ea300 : 2928 -> 2848
~ sub_ffffff8000b1585e -> sub_ffffff8000b157ee : 7202722 -> 7202834
```
