## MobileDevice

> `/System/Library/Templates/Data/Library/Apple/System/Library/PrivateFrameworks/MobileDevice.framework/Versions/A/MobileDevice`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__dof_MobileDev`
- `__TEXT.__dof_afc`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_selrefs`
- `__AUTH_CONST.__const`
- `__AUTH_CONST.__cfstring`
- `__AUTH_CONST.__objc_const`
- `__AUTH.__data`
- `__DATA.__data`

```diff

 1860.60.11.0.0
-  __TEXT.__text: 0x2b5610
+  __TEXT.__text: 0x2b59b0
   __TEXT.__objc_methlist: 0x3fbc
-  __TEXT.__const: 0x10ec80
-  __TEXT.__cstring: 0x7bbff
-  __TEXT.__gcc_except_tab: 0x53cc
+  __TEXT.__const: 0x10ed00
+  __TEXT.__cstring: 0x7bcae
+  __TEXT.__gcc_except_tab: 0x5438
   __TEXT.__oslogstring: 0xf37
   __TEXT.__ustring: 0xb0
   __TEXT.__dlopen_cstrs: 0x63

   - /usr/lib/libz.1.dylib
   Functions: 10462
   Symbols:   14354
-  CStrings:  17075
+  CStrings:  17078
 
Functions:
~ _lzfse_decode_lmd : 700 -> 704
~ _MapStaticContexts : 172 -> 168
~ _CTEvaluateBAASystemTestRoot : 156 -> 164
~ _CTEvaluateBAAUserTestRoot : 156 -> 164
~ _CTEvaluateCertsForPolicy : 732 -> 780
~ _X509ChainCheckPathWithOptions : 1584 -> 1596
~ __ZN17ACFUDataContainer14copyDirectDataEjm : 1452 -> 1908
~ __ZN12ACFUFTABFile15copyFWRefByNameERKNSt3__112basic_stringIcNS0_11char_traitsIcEENS0_9allocatorIcEEEEjj : 1188 -> 1584
CStrings:
+ "%s::%s: length out of range\n"
+ "%s::%s: requested range (offset %u length %u) is outside tag data (size %zu)\n"
+ "%s::%s: requested range (offset %u length %u) is outside tag size %u\n"
+ "Helsinki_Restore_Host-58.3.1"
+ "restore library built Dec  2 2026 at 00:54:40"
- "Helsinki_Restore_Host-58.2.3.1"
- "restore library built Nov 14 2026 at 15:24:39"
```
