## libswiftCore.dylib

> `/usr/lib/swift/libswiftCore.dylib`

```diff

 6.4.4.3.15
-  __TEXT.__text: 0x471bf4
+  __TEXT.__text: 0x471f98
   __TEXT.__lazy_helpers: 0x39c
   __TEXT.__init_offsets: 0x18
   __TEXT.__objc_methlist: 0x1e54
-  __TEXT.__cstring: 0x132e9
+  __TEXT.__cstring: 0x13409
   __TEXT.__const: 0xbb7ab
   __TEXT.__oslogstring: 0xb7
   __TEXT.__gcc_except_tab: 0xf0

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libswiftPrespecialized.dylib
-  Functions: 22279
-  Symbols:   39985
-  CStrings:  2814
+  Functions: 22281
+  Symbols:   39987
+  CStrings:  2819
 
Symbols:
+ __ZN5swift8Demangle9__runtime11TypeDecoderIN12_GLOBAL__N_122DecodedMetadataBuilderEE22isConcreteIntegerValueEPNS1_4NodeE
+ __ZN5swift8Demangle9__runtime11TypeDecoderIN12_GLOBAL__N_122DecodedMetadataBuilderEE22isValueGenericArgumentEPNS1_4NodeE
+ __ZNK12_GLOBAL__N_122DecodedMetadataBuilder29getValueGenericParameterFlagsEPKN5swift23TargetContextDescriptorINS1_9InProcessEEEj
- __ZNK12_GLOBAL__N_122DecodedMetadataBuilder23isValueGenericParameterEPKN5swift23TargetContextDescriptorINS1_9InProcessEEEj
CStrings:
+ "Builtin.FixedArray of %zd elements with stride %zu is too large to be representable\n"
+ "Tried to build a Builtin.FixedArray without metadata for the element type"
+ "type bound to a value generic parameter"
+ "type where a Builtin.FixedArray count is required"
+ "unresolved Builtin.FixedArray element type"
```
