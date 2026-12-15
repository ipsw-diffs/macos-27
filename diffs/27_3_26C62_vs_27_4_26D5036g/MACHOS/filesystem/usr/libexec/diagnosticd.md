## diagnosticd

> `/usr/libexec/diagnosticd`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_selrefs`
- `__DATA.__os_assumes_log`

```diff

-1966.60.8.0.0
-  __TEXT.__text: 0x8258
-  __TEXT.__auth_stubs: 0xcb0
+1966.80.4.0.0
+  __TEXT.__text: 0x8188
+  __TEXT.__auth_stubs: 0xcc0
   __TEXT.__objc_stubs: 0x3e0
   __TEXT.__const: 0x78
-  __TEXT.__cstring: 0x14fc
+  __TEXT.__cstring: 0x1520
   __TEXT.__objc_methname: 0x285
   __TEXT.__unwind_info: 0x228
   __DATA_CONST.__const: 0x850
   __DATA_CONST.__cfstring: 0x1e0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__auth_got: 0x660
+  __DATA_CONST.__auth_got: 0x668
   __DATA_CONST.__got: 0xd0
   __DATA_CONST.__auth_ptr: 0x10
   __DATA.__objc_selrefs: 0xf8

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
   Functions: 103
-  Symbols:   235
+  Symbols:   236
   CStrings:  183
 
Symbols:
+ __os_activity_stream_entry_v2_ingest
Functions:
~ sub_100002ce4 : 780 -> 792
~ sub_100003958 -> sub_100003964 : 2796 -> 2484
~ sub_100005454 -> sub_100005328 : 212 -> 396
~ sub_100005ae8 -> sub_100005a74 : 2416 -> 2420
~ sub_1000072f4 -> sub_100007284 : 936 -> 840
CStrings:
+ "Dropping malformed stream entry from pid %d"
+ "Dropping stream entry with unknown version from pid %d"
- "BUG IN LIBTRACE: Nope. Invalid stream object version"
- "entryData"
```
