## com.apple.driver.AppleMobileFileIntegrity

> `com.apple.driver.AppleMobileFileIntegrity`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`

```diff

   __TEXT.__cstring: 0x1bbab
   __TEXT.__const: 0x1998
   __TEXT.__os_log: 0x47a
-  __TEXT_EXEC.__text: 0x354e8
-  __TEXT_EXEC.__auth_stubs: 0x1230
+  __TEXT_EXEC.__text: 0x35548
+  __TEXT_EXEC.__auth_stubs: 0x1260
   __DATA.__data: 0xa42
   __DATA.__common: 0x100
   __DATA.__bss: 0x151

   __DATA_CONST.__kalloc_type: 0x1240
   __DATA_CONST.__kalloc_var: 0x1310
   __DATA_CONST.__assert: 0xdc
-  __DATA_CONST.__auth_got: 0x918
+  __DATA_CONST.__auth_got: 0x930
   __DATA_CONST.__got: 0xe0
   __DATA_CONST.__auth_ptr: 0x20
-  Functions: 1043
-  Symbols:   1979
+  Functions: 1046
+  Symbols:   1985
   CStrings:  3395
 
Symbols:
+ __ZN11LaunchFacts12launchIsExecEv
+ __ZN11LaunchFacts17launcherIsLaunchdEv
+ __ZN11LaunchFacts18launcherIsPlatformEv
+ _launch_constraint_data_get_caller_is_platform_binary
+ _launch_constraint_data_get_caller_is_xpc_launcher
+ _launch_constraint_data_get_is_exec
CStrings:
+ "15:53:44"
+ "Nov 14 2026"
- "17:57:01"
- "Nov 17 2026"
```
