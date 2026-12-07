## com.apple.driver.AppleSCDriver

> `com.apple.driver.AppleSCDriver`

```diff

 30.27.0.0.0
-  __TEXT.__cstring: 0x3dbc
-  __TEXT.__os_log: 0x69c7
+  __TEXT.__cstring: 0x3e8e
+  __TEXT.__os_log: 0x6a72
   __TEXT.__const: 0xf0
-  __TEXT_EXEC.__text: 0x1fd54
+  __TEXT_EXEC.__text: 0x200f0
   __TEXT_EXEC.__auth_stubs: 0x660
   __DATA.__data: 0x22d0
   __DATA.__common: 0x1c0

   __DATA_CONST.__auth_got: 0x330
   __DATA_CONST.__got: 0x100
   Functions: 530
-  Symbols:   1465
-  CStrings:  889
+  Symbols:   1470
+  CStrings:  901
 
Symbols:
+ __ZZ11ACE_Log_SetE11_os_log_fmt
+ __ZZ16ACE_Log_SetLevelE11_os_log_fmt
+ __ZZ17ACE_Log_PresetCfgE11_os_log_fmt
+ __ZZ17ACE_Log_PresetCfgE11_os_log_fmt_0
+ __ZZ17ACE_Log_UpdateCfgE11_os_log_fmt
Functions:
~ _ACE_Log_Set : 44 -> 260
~ _ACE_Log_SetLevel : 56 -> 272
~ _ACE_Log_UpdateCfg : 144 -> 340
~ _ACE_Log_SetCfg : 52 -> 60
~ __Z14ACE_Log_PresetPhj : 80 -> 112
~ _ACE_Log_PresetCfg : 372 -> 628
CStrings:
+ "%lld %d ACE %s: %s:%d %d 0x%llx"
+ "%lld %d ACE %s: %s:%d %d 0x%llx\n"
+ "%lld %d ACE %s: %s:%d %d 0x%x"
+ "%lld %d ACE %s: %s:%d %d 0x%x\n"
+ "%lld %d ACE %s: %s:%d %lld %lld %lld\n"
+ "%lld %d ACE %s: %s:%d %lld %lld %lld\n\n"
+ "%lld %d ACE %s: log id array exceeded %d"
+ "%lld %d ACE %s: log id array exceeded %d\n"
+ "18:26:40"
+ "18:26:42"
+ "18:26:52"
+ "ACE_Log_PresetCfg"
+ "ACE_Log_Set"
+ "ACE_Log_SetLevel"
+ "ACE_Log_UpdateCfg"
+ "Nov 14 2026"
- "20:38:05"
- "20:38:06"
- "20:38:16"
- "Nov 17 2026"
```
