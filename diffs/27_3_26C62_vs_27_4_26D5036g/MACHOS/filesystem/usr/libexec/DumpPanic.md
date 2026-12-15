## DumpPanic

> `/usr/libexec/DumpPanic`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_typeref`
- `__TEXT.__swift5_proto`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_data`

```diff

-41.60.3.0.0
-  __TEXT.__text: 0x2fbd4
-  __TEXT.__auth_stubs: 0x10d0
-  __TEXT.__objc_stubs: 0x2660
+41.80.5.0.0
+  __TEXT.__text: 0x2fe50
+  __TEXT.__auth_stubs: 0x10e0
+  __TEXT.__objc_stubs: 0x2680
   __TEXT.__objc_methlist: 0x944
-  __TEXT.__cstring: 0x2b3b
+  __TEXT.__cstring: 0x2bdb
   __TEXT.__objc_classname: 0x12c
   __TEXT.__objc_methtype: 0x580
-  __TEXT.__objc_methname: 0x216c
+  __TEXT.__objc_methname: 0x218c
   __TEXT.__const: 0x3b0
-  __TEXT.__gcc_except_tab: 0xc78
-  __TEXT.__oslogstring: 0x5578
+  __TEXT.__gcc_except_tab: 0xca4
+  __TEXT.__oslogstring: 0x5638
   __TEXT.__constg_swiftt: 0xdc
   __TEXT.__swift5_typeref: 0xc3
   __TEXT.__swift5_reflstr: 0x60

   __TEXT.__swift5_assocty: 0x18
   __TEXT.__swift5_proto: 0xc
   __TEXT.__swift5_types: 0x8
-  __TEXT.__unwind_info: 0xe78
+  __TEXT.__unwind_info: 0xe80
   __TEXT.__eh_frame: 0xa0
   __DATA_CONST.__const: 0x7f8
   __DATA_CONST.__cfstring: 0x22c0

   __DATA_CONST.__objc_arrayobj: 0xc0
   __DATA_CONST.__objc_dictobj: 0xa0
   __DATA_CONST.__objc_intobj: 0x78
-  __DATA_CONST.__auth_got: 0x880
+  __DATA_CONST.__auth_got: 0x888
   __DATA_CONST.__got: 0x288
   __DATA_CONST.__auth_ptr: 0xc0
-  __DATA.__objc_const: 0x11d0
-  __DATA.__objc_selrefs: 0xb30
-  __DATA.__objc_ivar: 0xb0
+  __DATA.__objc_const: 0x11f8
+  __DATA.__objc_selrefs: 0xb38
+  __DATA.__objc_ivar: 0xb4
   __DATA.__objc_data: 0x568
-  __DATA.__data: 0x400
+  __DATA.__data: 0x420
   __DATA.__common: 0x28
   __DATA.__bss: 0xc28
   __INFO_FILTER.__disable: 0x0

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 949
-  Symbols:   399
-  CStrings:  1409
+  Functions: 953
+  Symbols:   412
+  CStrings:  1417
 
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
+ "  -t, --intentional-panic\n              treat all inputs as intentional panic / test data\n\n"
+ "Embedded panic data could not be decoded; see the notes field in the full panic report for details."
+ "SOCD report is not AWL platform data, type: %d, expected: %d"
+ "SOCD report too small for AWLData header: %zu < %zu"
+ "SOCD report too small for AWLDataPlatform_v%d: %zu < %zu"
+ "TB,V_intentional_panic"
+ "The platform data version is too old, version: %d, minimum: 3"
+ "Unknown platform data version: %d, decoding as v4"
+ "_intentional_panic"
+ "failed to delete dumppanic in boot-args"
+ "hs:i:p:r:b:e:o:t"
+ "initWithUTF8String:"
+ "intentional-panic"
+ "intentional_panic"
+ "setIntentional_panic:"
- "%02llX"
- "Failed to decode embedded panic data"
- "SOCD report too small for AWLDataPlatform_v3: %zu < %zu"
- "The platform data is not with expected version, version: %d, expected: %d"
- "deleteBootArgDumppanic"
- "hs:i:p:r:b:e:o:"
- "initWithCString:encoding:"
```
