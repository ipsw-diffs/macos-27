## ssh-agent

> `/usr/bin/ssh-agent`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`

```diff

-369.61.1.0.0
-  __TEXT.__text: 0x30ec8
+369.80.3.0.0
+  __TEXT.__text: 0x30f78
   __TEXT.__auth_stubs: 0xcb0
   __TEXT.__const: 0x8f28
-  __TEXT.__cstring: 0x41f2
+  __TEXT.__cstring: 0x4224
   __TEXT.__unwind_info: 0x638
   __TEXT.__eh_frame: 0x110
   __DATA_CONST.__const: 0xa88

   - /usr/lib/libz.1.dylib
   Functions: 363
   Symbols:   223
-  CStrings:  643
+  CStrings:  645
 
Functions:
~ sub_100000b00 : 5760 -> 5936
CStrings:
+ "-l: ignoring -a/-T/command arguments"
+ "launch_activate_socket: %s"
+ "no sockets"
- "launch_activate_socket()"
```
