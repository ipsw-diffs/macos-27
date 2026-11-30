## uarpd

> `/usr/libexec/uarpd`

### Sections with Same Size but Changed Content

- `__TEXT.__gcc_except_tab`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__auth_got`
- `__DATA_CONST.__got`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-1587.60.14.0.0
-  __TEXT.__text: 0xadedc
+1587.61.2.0.0
+  __TEXT.__text: 0xae72c
   __TEXT.__auth_stubs: 0x960
-  __TEXT.__objc_stubs: 0xadc0
-  __TEXT.__objc_methlist: 0x8a48
-  __TEXT.__objc_methname: 0xfb70
+  __TEXT.__objc_stubs: 0xaec0
+  __TEXT.__objc_methlist: 0x8a88
+  __TEXT.__objc_methname: 0xfc6f
   __TEXT.__objc_classname: 0x1d25
-  __TEXT.__cstring: 0xb801
+  __TEXT.__cstring: 0xb8b4
   __TEXT.__objc_methtype: 0x2b3a
   __TEXT.__const: 0x140
   __TEXT.__gcc_except_tab: 0x208
-  __TEXT.__oslogstring: 0x9a2b
-  __TEXT.__unwind_info: 0x3368
-  __DATA_CONST.__const: 0x11e0
-  __DATA_CONST.__cfstring: 0x5780
+  __TEXT.__oslogstring: 0x9acb
+  __TEXT.__unwind_info: 0x3388
+  __DATA_CONST.__const: 0x11e8
+  __DATA_CONST.__cfstring: 0x57c0
   __DATA_CONST.__objc_classlist: 0x610
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x70

   __DATA_CONST.__objc_dictobj: 0x28
   __DATA_CONST.__auth_got: 0x4c0
   __DATA_CONST.__got: 0x670
-  __DATA.__objc_const: 0x10ab0
-  __DATA.__objc_selrefs: 0x33a8
-  __DATA.__objc_ivar: 0xb90
+  __DATA.__objc_const: 0x10ae0
+  __DATA.__objc_selrefs: 0x33e8
+  __DATA.__objc_ivar: 0xb94
   __DATA.__objc_data: 0x3ca0
   __DATA.__data: 0x548
   __DATA.__bss: 0x1178

   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libpcap.A.dylib
-  Functions: 4073
+  Functions: 4082
   Symbols:   223
-  CStrings:  5141
+  CStrings:  5160
 
CStrings:
+ "%s: %@ is not under %@, skipping cleanup"
+ "%s: Failed to remove TMAP ingestion folder at %@, error is %@"
+ "%s: cannot remove %@, error %@"
+ "%s: tempFolderPath is nil"
+ "-[UARPHostManager clearTMAPIngestionFolder]"
+ "-[UARPHostManager createTempFolderTMAPIngestion:error:]"
+ "-[UARPSuperBinaryLayer3 cleanupFilesAndFolder]"
+ "T@\"NSString\",C,V_tmapIngestionFolder"
+ "TmapIngestionFolder"
+ "_tmapIngestionFolder"
+ "cleanupFilesAndFolder"
+ "clearTMAPIngestionFolder"
+ "contentsOfDirectoryAtPath:error:"
+ "createTempFolderTMAPIngestion:error:"
+ "hasPrefix:"
+ "setTmapIngestionFolder:"
+ "stringByAppendingString:"
+ "tmapIngestionFolder"
+ "tmapingestion"
```
