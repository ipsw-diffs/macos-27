## com.apple.filesystems.smbfs

> `com.apple.filesystems.smbfs`

```diff

 579.60.8.0.0
   __TEXT.__const: 0xc35
   __TEXT.__cstring: 0x51c7
-  __TEXT.__os_log: 0x1801a
-  __TEXT_EXEC.__text: 0x846d4
+  __TEXT.__os_log: 0x18068
+  __TEXT_EXEC.__text: 0x84720
   __TEXT_EXEC.__auth_stubs: 0x1590
   __DATA.__data: 0x12d8
   __DATA.__bss: 0x107c

   __DATA_CONST.__auth_ptr: 0x8
   Functions: 798
   Symbols:   2327
-  CStrings:  2662
+  CStrings:  2663
 
Functions:
~ _smb3_msg_decrypt : 1852 -> 1848
~ _smb2_smb_parse_ioctl : 1276 -> 1356
CStrings:
+ "%s: FSCTL_DFS_GET_REFERRALS/PIPE data too long: ret_output_len=%u avail=%lld\n"
```
