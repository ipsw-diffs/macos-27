## mobile_obliterator

> `/usr/libexec/mobile_obliterator`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__got`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-402.60.6.0.0
-  __TEXT.__text: 0xd0f4
-  __TEXT.__auth_stubs: 0xa90
-  __TEXT.__objc_stubs: 0x17a0
-  __TEXT.__objc_methlist: 0x5f4
-  __TEXT.__cstring: 0x5551
+402.80.2.0.0
+  __TEXT.__text: 0xd210
+  __TEXT.__auth_stubs: 0xaa0
+  __TEXT.__objc_stubs: 0x17c0
+  __TEXT.__objc_methlist: 0x5fc
+  __TEXT.__cstring: 0x5608
   __TEXT.__const: 0x94
-  __TEXT.__objc_methname: 0x17c0
+  __TEXT.__objc_methname: 0x17ef
   __TEXT.__objc_classname: 0x6e
-  __TEXT.__objc_methtype: 0x516
+  __TEXT.__objc_methtype: 0x524
   __TEXT.__oslogstring: 0x97
   __TEXT.__gcc_except_tab: 0xc0
   __TEXT.__unwind_info: 0x340
-  __DATA_CONST.__const: 0x528
-  __DATA_CONST.__cfstring: 0x41a0
+  __DATA_CONST.__const: 0x558
+  __DATA_CONST.__cfstring: 0x4260
   __DATA_CONST.__objc_classlist: 0x20
   __DATA_CONST.__objc_protolist: 0x20
   __DATA_CONST.__objc_imageinfo: 0x8

   __DATA_CONST.__objc_arrayobj: 0x30
   __DATA_CONST.__objc_intobj: 0x18
   __DATA_CONST.__objc_dictobj: 0x50
-  __DATA_CONST.__auth_got: 0x558
+  __DATA_CONST.__auth_got: 0x560
   __DATA_CONST.__got: 0x168
   __DATA.__objc_const: 0xae8
-  __DATA.__objc_selrefs: 0x740
+  __DATA.__objc_selrefs: 0x748
   __DATA.__objc_ivar: 0x4c
   __DATA.__objc_data: 0x140
   __DATA.__data: 0x1f0
   __DATA.__common: 0x50
-  __DATA.__bss: 0xa8
+  __DATA.__bss: 0xb0
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics
   - /System/Library/Frameworks/DiskArbitration.framework/Versions/A/DiskArbitration

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libutil.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 190
-  Symbols:   226
-  CStrings:  1002
+  Functions: 191
+  Symbols:   227
+  CStrings:  1012
 
Symbols:
+ _time
CStrings:
+ "EACS @%ld, start=%ld, sanitize=%s, err=0x%lX"
+ "EndTimestamp"
+ "Failed to write obliteration telemetry to the '%s' NVRAM key"
+ "FailureCodes"
+ "SanitizeStatus"
+ "StartTimestamp"
+ "obliteration"
+ "success"
+ "v32@0:8q16@24"
+ "writeObliterationTelemetryWithStartTime:error:"
```
