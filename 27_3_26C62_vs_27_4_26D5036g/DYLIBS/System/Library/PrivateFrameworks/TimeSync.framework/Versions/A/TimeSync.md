## TimeSync

> `/System/Library/PrivateFrameworks/TimeSync.framework/Versions/A/TimeSync`

```diff

-1510.9.0.0.0
-  __TEXT.__text: 0x5ba60
-  __TEXT.__objc_methlist: 0x6e4c
+1530.1.0.0.0
+  __TEXT.__text: 0x5bdbc
+  __TEXT.__objc_methlist: 0x6e94
   __TEXT.__const: 0x2b8
   __TEXT.__oslogstring: 0x49d9
   __TEXT.__cstring: 0x8611
   __TEXT.__gcc_except_tab: 0xfac
-  __TEXT.__unwind_info: 0x25d0
+  __TEXT.__unwind_info: 0x2600
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0xa0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x28e0
+  __DATA_CONST.__objc_selrefs: 0x28f8
   __DATA_CONST.__objc_protorefs: 0x50
   __DATA_CONST.__objc_superrefs: 0x3a8
   __DATA_CONST.__objc_arraydata: 0x10

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 2964
-  Symbols:   5524
+  Functions: 2971
+  Symbols:   5535
   CStrings:  1259
 
Symbols:
+ -[TSDCgPTPClock portWithPortNumber:waitForRegistration:]
+ -[TSDCgPTPClock waitForRegistrationOfPortNumber:]
+ -[TSgPTPClock portWithPortNumber:waitForRegistration:]
+ -[TSgPTPClock waitForPortRegistration:]
+ -[_TSF_TSDgPTPClock portWithPortNumber:waitForRegistration:]
+ -[_TSF_TSDgPTPClock waitForRegistrationOfPortNumber:]
+ GCC_except_table47
+ GCC_except_table50
+ GCC_except_table64
+ GCC_except_table70
+ __waitForPortServiceWithNumber
+ _objc_msgSend$portWithPortNumber:waitForRegistration:
+ _objc_msgSend$waitForPortRegistration:
+ _objc_msgSend$waitForRegistrationOfPortNumber:
- GCC_except_table46
- GCC_except_table59
- GCC_except_table68
```
