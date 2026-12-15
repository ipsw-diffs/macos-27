## BulkSymbolication

> `/System/Library/PrivateFrameworks/BulkSymbolication.framework/Versions/A/BulkSymbolication`

```diff

-441.0.0.0.0
-  __TEXT.__text: 0xd408
+441.1.0.0.0
+  __TEXT.__text: 0xd778
   __TEXT.__objc_methlist: 0x98c
   __TEXT.__const: 0xa8
   __TEXT.__cstring: 0xc01

   __DATA_CONST.__objc_classlist: 0x58
   __DATA_CONST.__objc_protolist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x820
+  __DATA_CONST.__objc_selrefs: 0x828
   __DATA_CONST.__objc_superrefs: 0x58
   __DATA_CONST.__got: 0x140
   __AUTH_CONST.__const: 0x570

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   Functions: 293
-  Symbols:   803
+  Symbols:   804
   CStrings:  167
 
Symbols:
+ _objc_msgSend$containsObject:
Functions:
~ -[BKSJob _resultsForSymbolPayload:uuidToSymbolOwnerDict:] : 852 -> 808
~ -[BKSJob _processSymbolsPayload:uuidToSymbolOwnerDict:] : 132 -> 220
~ ___16-[BKSJob resume]_block_invoke_2 : 472 -> 1308
```
