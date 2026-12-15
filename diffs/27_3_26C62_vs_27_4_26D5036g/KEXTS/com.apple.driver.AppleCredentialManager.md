## com.apple.driver.AppleCredentialManager

> `com.apple.driver.AppleCredentialManager`

```diff

-949.60.3.0.0
-  __TEXT.__cstring: 0x1cd6d
+949.80.2.0.0
+  __TEXT.__cstring: 0x1cd86
   __TEXT.__const: 0x4a0
-  __TEXT_EXEC.__text: 0x7e388
+  __TEXT_EXEC.__text: 0x7e144
   __TEXT_EXEC.__auth_stubs: 0x760
   __DATA.__data: 0xa6c9
   __DATA.__common: 0x9c8

   __DATA_CONST.__auth_ptr: 0x30
   Functions: 1372
   Symbols:   2043
-  CStrings:  2971
+  CStrings:  2972
 
Symbols:
+ _copyCredentials.kalloc_type_view_9381
- _copyCredentials.kalloc_type_view_9376
Functions:
~ _evaluateConstraint : 5532 -> 5608
~ _verifyPolicyDoublePressBypass : 1592 -> 1520
~ _verifyPolicyPrague_macOS : 2924 -> 2656
~ _evaluateKofNSubrequirements : 84 -> 88
~ _verifyPolicyStockholmOslo_iOS_FaceID : 2976 -> 2656
CStrings:
+ "23:08:44"
+ "Dec  4 2026"
+ "Dec  4 2026, 23:09:05"
+ "kofn->subrequirements[i]"
- "18:00:54"
- "Nov 14 2026"
- "Nov 14 2026, 18:01:14"
```
