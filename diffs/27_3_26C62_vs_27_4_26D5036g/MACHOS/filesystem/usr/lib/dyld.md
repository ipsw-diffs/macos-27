## dyld

> `/usr/lib/dyld`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__AUTH_CONST.__const`
- `__DATA.__data`
- `__DATA_DIRTY.__all_image_info`
- `__DATA_DIRTY.__data`

```diff

-27200.1.0.0.0
-  __TEXT.__text: 0xa1a5c
-  __TEXT.__const: 0x1a98
-  __TEXT.__cstring: 0x139b5
+27300.0.0.0.0
+  __TEXT.__text: 0xa1a6c
+  __TEXT.__const: 0x1ab8
+  __TEXT.__cstring: 0x139ca
   __TEXT.__unwind_info: 0x35b0
   __DATA_CONST.__const: 0x2bd0
   __AUTH_CONST.__const: 0x63a8

   __DATA_DIRTY.__bss: 0x48
   __TPRO_CONST.__data: 0xe1
   __TPRO_CONST.__allocator: 0x20000
-  Functions: 3383
-  Symbols:   3413
+  Functions: 3384
+  Symbols:   3414
   CStrings:  2383
 
Symbols:
+ __Z6sha256NSt3__14spanIKhLm18446744073709551615EEES2_NS0_IhLm32EEE
+ __ZNK5dyld412RuntimeState19fileAlreadyHasTokenEPKcNSt3__14spanIhLm18446744073709551615EEE
+ __ZNK5dyld412RuntimeState36saveAppPrebuiltLoaderSetToDescriptorEPKNS_17PrebuiltLoaderSetENSt3__14spanIhLm18446744073709551615EEE
- __ZNK5dyld412RuntimeState23fileAlreadyHasBootTokenEPKcRKN5dyld35ArrayIhEE
- __ZNK5dyld412RuntimeState36saveAppPrebuiltLoaderSetToDescriptorEPKNS_17PrebuiltLoaderSetERKN5dyld35ArrayIhEE
CStrings:
+ "27300"
+ "@(#)VERSION:Darwin Ignition Sequence Version 1.0.0: Thu Dec  3 18:03:47 PST 2026; root:libignition-64~30890/libignition_core/RELEASE_ARM64E"
+ "Darwin Ignition Sequence Version 1.0.0: Thu Dec  3 18:03:47 PST 2026; root:libignition-64~30890/libignition_core/RELEASE_ARM64E"
+ "existing PrebuiltLoaderSet file not used because size, content hash, or boot-token differs\n"
+ "updating file attribute on existing PrebuiltLoaderSet file '%s'\n"
- "27200.1"
- "@(#)VERSION:Darwin Ignition Sequence Version 1.0.0: Tue Nov 17 21:05:55 PST 2026; root:libignition-64~30712/libignition_core/RELEASE_ARM64E"
- "Darwin Ignition Sequence Version 1.0.0: Tue Nov 17 21:05:55 PST 2026; root:libignition-64~30712/libignition_core/RELEASE_ARM64E"
- "existing PrebuiltLoaderSet file not used because boot-token differs\n"
- "updating boot attribute on existing PrebuiltLoaderSet file '%s'\n"
```
