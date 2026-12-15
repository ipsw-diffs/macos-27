## libUSBCfwflasher.dylib

> `/usr/lib/libUSBCfwflasher.dylib`

```diff

 40.0.0.0.0
-  __TEXT.__text: 0x2519c
+  __TEXT.__text: 0x2505c
   __TEXT.__init_offsets: 0x18
   __TEXT.__objc_methlist: 0x4fc
-  __TEXT.__cstring: 0x91ec
-  __TEXT.__const: 0x1680
+  __TEXT.__cstring: 0x8fb4
   __TEXT.__gcc_except_tab: 0x6e0
+  __TEXT.__const: 0x1670
   __TEXT.__oslogstring: 0x27bb
   __TEXT.__unwind_info: 0xa28
   __TEXT.__objc_stubs: 0x0

   __DATA_CONST.__objc_superrefs: 0x20
   __DATA_CONST.__got: 0x108
   __AUTH_CONST.__const: 0x238
-  __AUTH_CONST.__cfstring: 0x3160
+  __AUTH_CONST.__cfstring: 0x3020
   __AUTH_CONST.__objc_const: 0x720
   __AUTH_CONST.__weak_auth_got: 0x20
   __AUTH_CONST.__objc_intobj: 0x30

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   Functions: 483
-  Symbols:   1076
-  CStrings:  1226
+  Symbols:   1077
+  CStrings:  1216
 
Symbols:
+ GCC_except_table107
+ GCC_except_table165
- GCC_except_table108
Functions:
~ -[iecsUpdater flash:andErrorResponse:] : 11644 -> 11324
CStrings:
+ "3679.80.5b76"
+ "AstrisArmProbeServer-3679.80.5~76 (FizzDSeed tools)"
- "3679.60.14b346"
- "AstrisArmProbeServer-3679.60.14~346 (FizzC tools)"
- "Attempting to un-bork firmware... status = 0x%X"
- "Command set required to update this HW is not available.  Update process is forced to abort."
- "Failed to write \"MAGIC\" data or send memory modify command. status=0x%02x"
- "Firmware appears to be within the range known to have a broken update path.  Attempting to fix"
- "MEMm response: %02X %02X %02X %02X"
- "Memory modify failed and out of retries.  Aborting as retries were exhausted"
- "Modifying memory..."
- "Retrying memory modify command as it looks like it didn't execute..."
- "Should think SFWu now usable"
- "useBorkedSFWWorkarounds: %s"
```
