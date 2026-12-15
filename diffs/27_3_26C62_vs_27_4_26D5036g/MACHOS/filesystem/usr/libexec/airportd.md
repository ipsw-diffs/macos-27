## airportd

> `/usr/libexec/airportd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__got`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-19180.3.0.0.0
-  __TEXT.__text: 0xde2cc
+19185.1.0.0.0
+  __TEXT.__text: 0xde470
   __TEXT.__auth_stubs: 0x2040
-  __TEXT.__objc_stubs: 0x102c0
+  __TEXT.__objc_stubs: 0x102e0
   __TEXT.__objc_methlist: 0x5680
   __TEXT.__const: 0xb28
-  __TEXT.__objc_methname: 0x14a56
+  __TEXT.__objc_methname: 0x14a74
   __TEXT.__objc_classname: 0x3be
   __TEXT.__objc_methtype: 0x3400
   __TEXT.__gcc_except_tab: 0x2114
-  __TEXT.__cstring: 0x2e111
+  __TEXT.__cstring: 0x2e0c3
   __TEXT.__oslogstring: 0x16dd
   __TEXT.__unwind_info: 0x2d80
   __DATA_CONST.__const: 0x3270
-  __DATA_CONST.__cfstring: 0x9b00
+  __DATA_CONST.__cfstring: 0x9b20
   __DATA_CONST.__objc_classlist: 0x128
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x48

   __DATA_CONST.__got: 0x940
   __DATA_CONST.__auth_ptr: 0x28
   __DATA.__objc_const: 0x6938
-  __DATA.__objc_selrefs: 0x4938
+  __DATA.__objc_selrefs: 0x4940
   __DATA.__objc_ivar: 0x728
   __DATA.__objc_data: 0xb90
   __DATA.__data: 0x424

   - /usr/lib/libz.1.dylib
   Functions: 2826
   Symbols:   837
-  CStrings:  7572
+  CStrings:  7574
 
Functions:
~ sub_10000a9e8 : 3556 -> 3580
~ sub_100021200 -> sub_100021218 : 620 -> 624
~ sub_100022780 -> sub_10002279c : 3828 -> 3836
~ sub_100040418 -> sub_10004043c : 832 -> 840
~ sub_100054d78 -> sub_100054da4 : 3060 -> 3148
~ sub_100072cb8 -> sub_100072d3c : 1448 -> 1460
~ sub_10007a7c0 -> sub_10007a850 : 3656 -> 3660
~ sub_10008eadc -> sub_10008eb70 : 1244 -> 1248
~ sub_100092134 -> sub_1000921cc : 940 -> 980
~ sub_10009b080 -> sub_10009b140 : 2096 -> 2132
~ sub_1000a4388 -> sub_1000a446c : 712 -> 716
~ sub_1000bd37c -> sub_1000bd464 : 872 -> 876
~ sub_1000bd7d4 -> sub_1000bd8c0 : 860 -> 872
~ sub_1000bdc24 -> sub_1000bdd1c : 840 -> 844
~ sub_1000be064 -> sub_1000be160 : 812 -> 816
~ sub_1000be480 -> sub_1000be580 : 804 -> 824
~ sub_1000cac38 -> sub_1000cad4c : 2480 -> 2464
~ sub_1000cb5e8 -> sub_1000cb6ec : 1436 -> 1488
~ sub_1000cc66c -> sub_1000cc7a4 : 1236 -> 1316
~ sub_1000de0c8 -> sub_1000de250 : 680 -> 708
CStrings:
+ "%02x:%02x:%02x:%02x:%02x:%02x"
+ "%s: Dropping frame, unknown ether source (%@)\n"
+ "<%s[%d]> %s: Dropping frame, unknown ether source (%@)\n"
+ "<%s[%d]> %s: Starting WoW notification exchange with %@ on %@\n"
+ "<%s[%d]> <HOSTAP> START HOSTAP resolved MAC(%@)\n"
+ "setPrivateMacNetworkTypeHome:"
- "%s: Dropping frame, unknown ether source (%02x:%02x:%02x:%02x:%02x:%02x)\n"
- "<%s[%d]> %s: Dropping frame, unknown ether source (%02x:%02x:%02x:%02x:%02x:%02x)\n"
- "<%s[%d]> %s: Starting WoW notification exchange with %02x:%02x:%02x:%02x:%02x:%02x on %@\n"
- "<%s[%d]> <HOSTAP> START HOSTAP resolved MAC(%02x:%02x:%02x:%02x:%02x:%02x)\n"
```
