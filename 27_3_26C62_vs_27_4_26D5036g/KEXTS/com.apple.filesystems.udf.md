## com.apple.filesystems.udf

> `com.apple.filesystems.udf`

```diff

-331.60.4.0.0
+331.80.5.0.0
   __TEXT.__const: 0x1b08
-  __TEXT.__cstring: 0x33bc
-  __TEXT_EXEC.__text: 0x2ffc8
+  __TEXT.__cstring: 0x34a2
+  __TEXT_EXEC.__text: 0x3008c
   __TEXT_EXEC.__auth_stubs: 0xa70
   __DATA.__data: 0x4f8
   __DATA.__common: 0x4d0

   __DATA_CONST.__got: 0x20
   Functions: 858
   Symbols:   1190
-  CStrings:  368
+  CStrings:  372
 
Functions:
~ __ZN12UDFAllocDesc15AppendAllocDescEtjxjPi : 1092 -> 1104
~ __ZN8DynArray6InsertEmPv : 192 -> 196
~ __ZN16UDFStreamDirNodeC2EP8UDFMountRK14UDFLogicalAddrjP11UDFFileNodePKctPhb : 372 -> 412
~ __ZN22UDFForgedStreamDirNodeC2EP8UDFMountRK14UDFLogicalAddrjP11UDFFileNodePKctPh : 168 -> 176
~ __Z13CreateUDFNodeP8UDFMountj13UDFNodeIdTypePKcmP7UDFNodexPK14UDFLogicalAddrPS5_ : 972 -> 1012
~ __ZN19UDFVirtualPartition10FreeExtentEjjPi : 180 -> 272
CStrings:
+ "Creating stream dir node with invalid parent node type %d"
+ "UDFVirtualPartition::FreeExtent: VAT page %zu for blknum %u out of range"
+ "UDFVirtualPartition::FreeExtent: blknum %u out of range"
+ "stream dir has invalid parent node type %d"
```
