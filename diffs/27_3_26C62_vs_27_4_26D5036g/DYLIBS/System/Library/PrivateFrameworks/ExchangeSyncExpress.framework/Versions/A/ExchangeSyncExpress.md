## ExchangeSyncExpress

> `/System/Library/PrivateFrameworks/ExchangeSyncExpress.framework/Versions/A/ExchangeSyncExpress`

```diff

-2080.300.51.0.0
-  __TEXT.__text: 0x9a78
-  __TEXT.__objc_methlist: 0x83c
+2080.400.21.0.0
+  __TEXT.__text: 0x9bf4
+  __TEXT.__objc_methlist: 0x84c
   __TEXT.__const: 0x78
-  __TEXT.__gcc_except_tab: 0x5a8
   __TEXT.__cstring: 0x4bd
-  __TEXT.__oslogstring: 0x715
-  __TEXT.__unwind_info: 0x520
+  __TEXT.__gcc_except_tab: 0x5b8
+  __TEXT.__oslogstring: 0x743
+  __TEXT.__unwind_info: 0x528
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_classlist: 0x58
   __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4d8
+  __DATA_CONST.__objc_selrefs: 0x4e8
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x58
   __DATA_CONST.__got: 0xd8
-  __AUTH_CONST.__const: 0x490
+  __AUTH_CONST.__const: 0x460
   __AUTH_CONST.__cfstring: 0x460
   __AUTH_CONST.__objc_const: 0x1120
   __AUTH_CONST.__auth_got: 0x0

   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 270
-  Symbols:   602
+  Functions: 272
+  Symbols:   606
   CStrings:  92
 
Symbols:
+ -[ESDConnection _discardConnectionForGeneration:]
+ -[ESDConnection _serverConnectionDiedForGeneration:]
+ GCC_except_table101
+ GCC_except_table108
+ GCC_except_table115
+ GCC_except_table119
+ GCC_except_table122
+ GCC_except_table126
+ GCC_except_table130
+ GCC_except_table134
+ GCC_except_table147
+ GCC_except_table151
+ GCC_except_table155
+ GCC_except_table158
+ GCC_except_table161
+ GCC_except_table50
+ GCC_except_table53
+ GCC_except_table60
+ GCC_except_table78
+ GCC_except_table88
+ GCC_except_table93
+ ___49-[ESDConnection _discardConnectionForGeneration:]_block_invoke
+ _objc_msgSend$_discardConnectionForGeneration:
+ _objc_msgSend$_serverConnectionDiedForGeneration:
+ _objc_msgSend$invalidate
- -[ESDConnection _serverConnectionDied]
- GCC_except_table106
- GCC_except_table109
- GCC_except_table117
- GCC_except_table120
- GCC_except_table124
- GCC_except_table128
- GCC_except_table132
- GCC_except_table143
- GCC_except_table149
- GCC_except_table153
- GCC_except_table156
- GCC_except_table159
- GCC_except_table51
- GCC_except_table58
- GCC_except_table76
- GCC_except_table86
- GCC_except_table89
- GCC_except_table99
- ___block_descriptor_40_e8_32w_e5_v8?0l
- _objc_msgSend$_serverConnectionDied
CStrings:
+ "Connection to [%{public}@] interrupted; discarding it so the next request reconnects"
- "Connection to [%{public}@] interrupted"
```
