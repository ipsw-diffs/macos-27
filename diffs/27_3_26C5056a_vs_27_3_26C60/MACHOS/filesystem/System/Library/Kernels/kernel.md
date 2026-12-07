## kernel

> `/System/Library/Kernels/kernel`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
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

 13432.61.2.0.0
-  __TEXT.__text: 0x913810
+  __TEXT.__text: 0x9136e0
   __TEXT.__const: 0x45990
   __TEXT.__os_log: 0x4d2fb
-  __TEXT.__cstring: 0xa4be1
+  __TEXT.__cstring: 0xa4b91
   __TEXT.__eh_frame: 0x118
   __DATA.__lock_grp: 0x16950
   __DATA.__data: 0x83c40

   __PRELINK_TEXT.__text: 0x0
   __PRELINK_INFO.__info: 0x0
   __LINKINFO.__symbolsets: 0x4e531
-  __CTF.__ctf: 0xd2469
-  Functions: 27225
+  __CTF.__ctf: 0xd246a
+  Functions: 27226
   Symbols:   24480
-  CStrings:  26250
+  CStrings:  26249
 
CStrings:
- "com.apple.private.enable-coredump-on-panic-seed-privacy-approved"
```
