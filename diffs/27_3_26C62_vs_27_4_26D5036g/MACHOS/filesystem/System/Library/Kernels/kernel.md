## kernel

> `/System/Library/Kernels/kernel`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__eh_frame`
- `__DATA.__data`
- `__DATA_CONST.__const`
- `__DATA_CONST.__kalloc_var`
- `__DATA_CONST.__assert`
- `__DATA_CONST.__kern_brk_desc`
- `__DATA_CONST.__sdt`
- `__DATA_CONST.__mod_init_func`
- `__DATA_CONST.__got`
- `__KLDDATA.__init`
- `__KLDDATA.__init_entry_set`
- `__KLDDATA.__static_ifinit`
- `__LASTDATA_CONST.__mod_init_func`
- `__LINKINFO.__symbolsets`

```diff

-13432.61.2.0.0
-  __TEXT.__text: 0x9136e0
+13432.80.42.0.0
+  __TEXT.__text: 0x914240
   __TEXT.__const: 0x45990
-  __TEXT.__os_log: 0x4d2fb
-  __TEXT.__cstring: 0xa4b91
+  __TEXT.__os_log: 0x4d38b
+  __TEXT.__cstring: 0xa4c4e
   __TEXT.__eh_frame: 0x118
   __DATA.__lock_grp: 0x16950
   __DATA.__data: 0x83c40

   __DATA.__common: 0x1bde30
   __DATA.__bss: 0x88990
   __DATA_CONST.__const: 0xa41b8
-  __DATA_CONST.__kalloc_type: 0x17d80
+  __DATA_CONST.__kalloc_type: 0x17cc0
   __DATA_CONST.__kalloc_var: 0x7ee0
   __DATA_CONST.__assert: 0xf8c
   __DATA_CONST.__kern_brk_desc: 0x60

   __PRELINK_TEXT.__text: 0x0
   __PRELINK_INFO.__info: 0x0
   __LINKINFO.__symbolsets: 0x4e531
-  __CTF.__ctf: 0xd246a
-  Functions: 27226
-  Symbols:   24480
-  CStrings:  26249
+  __CTF.__ctf: 0xd2478
+  Functions: 27234
+  Symbols:   24484
+  CStrings:  26254
 
Symbols:
+ __ZNK24IOUserServerCheckInToken16copyKextBundleIDEv
+ _ifa_ifwithaddr_nobroadcast
+ _ifa_ifwithaddr_nobroadcast_locked
+ _vm_fault_account_first_write
CStrings:
+ "%s: IP total length %u < header length %u"
+ "%s: truncated DHCP packet, UDP length %u < %zu"
+ "DK: %s-0x%qx::Create(%s-0x%qx): ignoring bundleID %s, check-in token has %s\n"
+ "Only %d of the %d sub-upls within the Vector UPL are already mapped @%s:%d"
+ "com.apple.private.enable-coredump-on-panic-seed-privacy-approved"
+ "com.apple.private.network.pfkey"
- "Only %d of the %d sub-upls within the Vector UPL are alread mapped @%s:%d"
```
