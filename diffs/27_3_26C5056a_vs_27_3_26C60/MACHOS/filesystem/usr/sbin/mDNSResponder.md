## mDNSResponder

> `/usr/sbin/mDNSResponder`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

 3111.60.12.0.0
-  __TEXT.__text: 0x106f74
+  __TEXT.__text: 0x106fa8
   __TEXT.__auth_stubs: 0x3000
   __TEXT.__objc_stubs: 0xf00
   __TEXT.__objc_methlist: 0x2a4
   __TEXT.__const: 0x15dc
-  __TEXT.__cstring: 0x18b17
+  __TEXT.__cstring: 0x18b67
   __TEXT.__gcc_except_tab: 0x3fc
   __TEXT.__oslogstring: 0x200c0
   __TEXT.__objc_classname: 0x5fe

   - /usr/lib/libxml2.2.dylib
   Functions: 1809
   Symbols:   3827
-  CStrings:  4578
+  CStrings:  4580
 
Functions:
~ _putRData : 2316 -> 2384
~ _SetRData : 4792 -> 4784
~ _SanityCheckBitMap : 180 -> 172
CStrings:
+ "SetRData: Malformed NAPTR rdlength %d, rr->rdlength %d, savelen %d, name %##s"
+ "SetRData: Malformed TSIG/TKEY rdlength %d, rr->rdlength %d, rlen %d, name %##s"
+ "putRData: invalid NSEC length %d"
+ "putRData: invalid NSEC window length %d, avail %d"
- "SetRData: Malformed NAPTR rdlength %d, rr->rdlength %d, bmaplen %d, name %##s"
- "SetRData: Malformed TSIG/TKEY rdlength %d, rr->rdlength %d, bmaplen %d, name %##s"
```
