## scodec_host_v1.im4p

> `Firmware/scodec/scodec_host_v1.im4p`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__DATA.__const`
- `__DATA.__data`
- `__DATA._rtk_patchbay`
- `__DATA._rtk_mtab`
- `__DATA._afk_sys_objt`
- `__DATA.__mod_init_func`

```diff

-  __TEXT.__text: 0x4cf10
+  __TEXT.__text: 0x4cf14
   __TEXT.__const: 0x3938
   __TEXT.__cstring: 0x2a21
   __TEXT.__init_offsets: 0x0

   __DATA.__zerofill: 0x89538
   __OS_LOG.__string: 0x2dab
   Functions: 1068
-  Symbols:   3738
+  Symbols:   3737
   CStrings:  733
 
Symbols:
+ /AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.4.Internal.sdk/usr/local/standalone/RTKit/usr/lib/Debug/armv8_chinook_Oz_flto_pac/libc11.a(bzero.S~armv8_chinook_Oz_flto_pac.o)
+ /AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.4.Internal.sdk/usr/local/standalone/RTKit/usr/lib/Debug/armv8_chinook_Oz_flto_pac/libc11.a(memcmp.S~armv8_chinook_Oz_flto_pac.o)
+ /AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.4.Internal.sdk/usr/local/standalone/RTKit/usr/lib/Debug/armv8_chinook_Oz_flto_pac/libc11.a(memmove.S~armv8_chinook_Oz_flto_pac.o)
+ /AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.4.Internal.sdk/usr/local/standalone/RTKit/usr/lib/Debug/armv8_chinook_Oz_flto_pac/libc11.a(stack_protector.c~armv8_chinook_Oz_flto_pac.o)
+ /AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.4.Internal.sdk/usr/local/standalone/RTKit/usr/lib/Debug/armv8_chinook_Oz_flto_pac/libplatform~asc_v7_no_lib.a(hibernate.S~armv8_chinook_Oz_flto_pac.o)
+ /AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.4.Internal.sdk/usr/local/standalone/RTKit/usr/lib/Debug/armv8_chinook_Oz_flto_pac/libplatform~asc_v7_no_lib.a(start_anywhere_4k_link16m.S~armv8_chinook_Oz_flto_pac.o)
+ /AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.4.Internal.sdk/usr/local/standalone/RTKit/usr/lib/Debug/armv8_chinook_Oz_flto_pac/libplatform~asc_v7_no_lib.a(vectors.S~armv8_chinook_Oz_flto_pac.o)
+ /AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.4.Internal.sdk/usr/local/standalone/RTKit/usr/lib/Debug/armv8_chinook_Oz_flto_pac/libplatform~asc_v7_no_lib.a(wfi_workarounds.S~armv8_chinook_Oz_flto_pac.o)
- /AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/usr/local/standalone/RTKit/usr/lib/Debug/armv8_chinook_Oz_flto_pac/libc11.a(bzero.S~armv8_chinook_Oz_flto_pac.o)
- /AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/usr/local/standalone/RTKit/usr/lib/Debug/armv8_chinook_Oz_flto_pac/libc11.a(memcmp.S~armv8_chinook_Oz_flto_pac.o)
- /AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/usr/local/standalone/RTKit/usr/lib/Debug/armv8_chinook_Oz_flto_pac/libc11.a(memmove.S~armv8_chinook_Oz_flto_pac.o)
- /AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/usr/local/standalone/RTKit/usr/lib/Debug/armv8_chinook_Oz_flto_pac/libc11.a(stack_protector.c~armv8_chinook_Oz_flto_pac.o)
- /AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/usr/local/standalone/RTKit/usr/lib/Debug/armv8_chinook_Oz_flto_pac/libplatform~asc_v7_no_lib.a(hibernate.S~armv8_chinook_Oz_flto_pac.o)
- /AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/usr/local/standalone/RTKit/usr/lib/Debug/armv8_chinook_Oz_flto_pac/libplatform~asc_v7_no_lib.a(start_anywhere_4k_link16m.S~armv8_chinook_Oz_flto_pac.o)
- /AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/usr/local/standalone/RTKit/usr/lib/Debug/armv8_chinook_Oz_flto_pac/libplatform~asc_v7_no_lib.a(vectors.S~armv8_chinook_Oz_flto_pac.o)
- /AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/usr/local/standalone/RTKit/usr/lib/Debug/armv8_chinook_Oz_flto_pac/libplatform~asc_v7_no_lib.a(wfi_workarounds.S~armv8_chinook_Oz_flto_pac.o)
- _OUTLINED_FUNCTION_631
Functions:
~ _icu_alloc_hashtable_entry : 116 -> 120
~ _handle_flow_error : 120 -> 124
~ __rtk_semaphore_thread_change_priority : 280 -> 284
~ _OUTLINED_FUNCTION_388 : 3872 -> 3864
```
