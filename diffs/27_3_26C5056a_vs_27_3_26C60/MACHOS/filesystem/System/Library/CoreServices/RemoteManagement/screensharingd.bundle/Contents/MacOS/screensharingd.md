## screensharingd

> `/System/Library/CoreServices/RemoteManagement/screensharingd.bundle/Contents/MacOS/screensharingd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 768.6.0.0.0
-  __TEXT.__text: 0x78560
-  __TEXT.__auth_stubs: 0x1e10
+  __TEXT.__text: 0x787a8
+  __TEXT.__auth_stubs: 0x1e20
   __TEXT.__objc_stubs: 0x2140
   __TEXT.__objc_methlist: 0xd58
   __TEXT.__const: 0x2390
-  __TEXT.__oslogstring: 0xd1bf
-  __TEXT.__cstring: 0x14b90
+  __TEXT.__oslogstring: 0xd1c4
+  __TEXT.__cstring: 0x14bbb
   __TEXT.__gcc_except_tab: 0x194
   __TEXT.__objc_methname: 0x2373
   __TEXT.__objc_classname: 0xde

   __DATA_CONST.__objc_superrefs: 0x48
   __DATA_CONST.__objc_arraydata: 0x48
   __DATA_CONST.__objc_arrayobj: 0x30
-  __DATA_CONST.__auth_got: 0xf18
+  __DATA_CONST.__auth_got: 0xf20
   __DATA_CONST.__got: 0x318
   __DATA_CONST.__auth_ptr: 0x28
   __DATA.__objc_const: 0x1080

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 1167
-  Symbols:   589
-  CStrings:  3038
+  Functions: 1168
+  Symbols:   590
+  CStrings:  3040
 
Symbols:
+ _nanosleep
CStrings:
+ "ConnectionReadyToClose"
+ "WakeSelectLoop"
+ "WakeSelectLoop write to pipe failed: %s"
+ "authentication timed out for viewer %d"
+ "close requested during viewer authentication"
+ "shutdown error %s"
- "*****exit gInitPrefsCR err %d"
- "RequestConnectionClose write to pipe failed: %s"
- "close descriptor of viewer %d"
- "error closing descriptor: %s"
```
