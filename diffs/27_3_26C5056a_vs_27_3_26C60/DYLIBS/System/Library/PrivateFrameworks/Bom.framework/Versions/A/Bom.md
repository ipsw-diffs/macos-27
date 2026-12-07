## Bom

> `/System/Library/PrivateFrameworks/Bom.framework/Versions/A/Bom`

```diff

 282.0.0.0.0
-  __TEXT.__text: 0x61da4
-  __TEXT.__cstring: 0x13e5e
+  __TEXT.__text: 0x621f8
+  __TEXT.__cstring: 0x13e87
   __TEXT.__const: 0x1738
   __TEXT.__oslogstring: 0x10b9
-  __TEXT.__unwind_info: 0xfd8
+  __TEXT.__unwind_info: 0xfe0
   __TEXT.__auth_stubs: 0x0
   __DATA_CONST.__const: 0x998
   __DATA_CONST.__got: 0x0

   - /usr/lib/libarchive.2.dylib
   - /usr/lib/libbz2.1.0.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 1123
-  Symbols:   1603
-  CStrings:  2504
+  Functions: 1125
+  Symbols:   1605
+  CStrings:  2505
 
Symbols:
+ __verifyPathIsEncapsulated
+ _path_is_within_root
Functions:
~ __BOMFileDirectRead : 940 -> 964
~ _BOMPKZipReadLocalHeader : 1104 -> 1124
~ __checkForDestinationConflict : 696 -> 876
~ __copyFile : 9692 -> 9624
~ _BOMPKZipReadCentralHeader : 728 -> 748
~ _parse_entry_pkzip : 5444 -> 5572
~ _create_entry_filesystem : 6920 -> 7188
+ _path_is_within_root
~ _BOMBomHLIndexGet : 236 -> 276
~ __BOMCopierCopyFromPKZip : 2468 -> 2416
+ __verifyPathIsEncapsulated
~ _BOMCPIOReadHeader : 564 -> 576
~ _BOMCPIOSeek : 248 -> 252
~ _parse_copier_options : 12160 -> 12200
CStrings:
+ "Nov 14 2026"
+ "PKZip file name contains an embedded NUL"
- "Nov 17 2026"
```
