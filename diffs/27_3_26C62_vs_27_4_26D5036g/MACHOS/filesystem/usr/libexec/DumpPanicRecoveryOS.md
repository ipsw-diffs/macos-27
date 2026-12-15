## DumpPanicRecoveryOS

> `/usr/libexec/DumpPanicRecoveryOS`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-41.60.3.0.0
-  __TEXT.__text: 0x294a8
-  __TEXT.__auth_stubs: 0xc30
+41.80.5.0.0
+  __TEXT.__text: 0x296a4
+  __TEXT.__auth_stubs: 0xc40
   __TEXT.__objc_stubs: 0x2120
-  __TEXT.__objc_methlist: 0x78c
+  __TEXT.__objc_methlist: 0x774
   __TEXT.__const: 0x260
-  __TEXT.__objc_methname: 0x1bfd
-  __TEXT.__cstring: 0x2662
-  __TEXT.__oslogstring: 0x4fae
+  __TEXT.__objc_methname: 0x1be0
+  __TEXT.__cstring: 0x269a
+  __TEXT.__oslogstring: 0x506e
   __TEXT.__objc_classname: 0xe9
   __TEXT.__objc_methtype: 0x540
-  __TEXT.__gcc_except_tab: 0xb38
-  __TEXT.__unwind_info: 0xd40
+  __TEXT.__gcc_except_tab: 0xb64
+  __TEXT.__unwind_info: 0xd48
   __DATA_CONST.__const: 0x6a0
   __DATA_CONST.__cfstring: 0x2140
   __DATA_CONST.__objc_classlist: 0x60

   __DATA_CONST.__objc_arrayobj: 0xa8
   __DATA_CONST.__objc_dictobj: 0x78
   __DATA_CONST.__objc_intobj: 0x90
-  __DATA_CONST.__auth_got: 0x630
+  __DATA_CONST.__auth_got: 0x638
   __DATA_CONST.__got: 0x1e0
   __DATA_CONST.__auth_ptr: 0x28
-  __DATA.__objc_const: 0xe38
-  __DATA.__objc_selrefs: 0x9b0
+  __DATA.__objc_const: 0xe30
+  __DATA.__objc_selrefs: 0x9a8
   __DATA.__objc_ivar: 0x8c
   __DATA.__objc_data: 0x3c0
   __DATA.__data: 0x228

   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 857
-  Symbols:   275
-  CStrings:  1274
+  Functions: 859
+  Symbols:   288
+  CStrings:  1276
 
Symbols:
+ _CFDataGetLength
+ __ZNSt3__122__libcpp_verbose_abortEPKcz
+ __ZSt7nothrow
+ __ZTVN10__cxxabiv117__class_type_infoE
+ __ZTVN10__cxxabiv120__si_class_type_infoE
+ __ZdaPvSt19__type_descriptor_t
+ __ZdlPvSt19__type_descriptor_t
+ __ZnamRKSt9nothrow_t
+ __ZnwmRKSt9nothrow_t
+ __ZnwmSt19__type_descriptor_t
+ ___cxa_pure_virtual
+ ___tolower
+ _vsnprintf
CStrings:
+ "Embedded panic data could not be decoded; see the notes field in the full panic report for details."
+ "SOCD report is not AWL platform data, type: %d, expected: %d"
+ "SOCD report too small for AWLData header: %zu < %zu"
+ "SOCD report too small for AWLDataPlatform_v%d: %zu < %zu"
+ "The platform data version is too old, version: %d, minimum: 3"
+ "Unknown platform data version: %d, decoding as v4"
+ "failed to delete dumppanic in boot-args"
+ "initWithUTF8String:"
- "%02llX"
- "Failed to decode embedded panic data"
- "SOCD report too small for AWLDataPlatform_v3: %zu < %zu"
- "The platform data is not with expected version, version: %d, expected: %d"
- "deleteBootArgDumppanic"
- "initWithCString:encoding:"
```
