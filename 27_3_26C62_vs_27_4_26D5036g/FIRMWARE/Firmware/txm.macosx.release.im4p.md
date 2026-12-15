## txm.macosx.release.im4p

> `Firmware/txm.macosx.release.im4p`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`
- `__DATA_CONST.__const`
- `__DATA_CONST.__auth_ptr`
- `__TEXT_BOOT_EXEC.__text`
- `__DATA.__data`

```diff

   __TEXT.__chain_starts: 0x14
   __DATA_CONST.__const: 0x10148
   __DATA_CONST.__auth_ptr: 0x80
-  __TEXT_EXEC.__text: 0x4fc74
+  __TEXT_EXEC.__text: 0x4fcbc
   __TEXT_EXEC.__exc: 0x8a0
   __TEXT_BOOT_EXEC.__text: 0x4060
   __TEXT_BOOT_EXEC.__bootcode: 0x278
Functions:
~ sub_fffffff017061924 : 564 -> 572
~ sub_fffffff01706585c -> sub_fffffff017065864 : 904 -> 952
~ sub_fffffff0170687dc -> sub_fffffff017068814 : 1484 -> 1500
CStrings:
+ "@(#)VERSION:Code Signing Monitor Image4 Module Version 7.0.0: Wed Dec  2 00:50:55 PST 2026; root:AppleImage4_txm-374~9522/libimage4_TXM/RELEASE_ARM64E"
+ "Code Signing Monitor Image4 Module Version 7.0.0: Wed Dec  2 00:50:55 PST 2026; root:AppleImage4_txm-374~9522/libimage4_TXM/RELEASE_ARM64E"
- "@(#)VERSION:Code Signing Monitor Image4 Module Version 7.0.0: Sat Nov 14 15:23:32 PST 2026; root:AppleImage4_txm-374~9387/libimage4_TXM/RELEASE_ARM64E"
- "Code Signing Monitor Image4 Module Version 7.0.0: Sat Nov 14 15:23:32 PST 2026; root:AppleImage4_txm-374~9387/libimage4_TXM/RELEASE_ARM64E"
```
