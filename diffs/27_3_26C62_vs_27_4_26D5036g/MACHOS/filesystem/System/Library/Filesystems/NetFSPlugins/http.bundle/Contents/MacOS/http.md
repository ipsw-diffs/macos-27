## http

> `/System/Library/Filesystems/NetFSPlugins/http.bundle/Contents/MacOS/http`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__data`

```diff

-413.60.1.0.1
-  __TEXT.__text: 0x3ea8
-  __TEXT.__auth_stubs: 0x720
-  __TEXT.__cstring: 0x1242
-  __TEXT.__unwind_info: 0xd0
+413.60.3.0.0
+  __TEXT.__text: 0x411c
+  __TEXT.__auth_stubs: 0x730
+  __TEXT.__cstring: 0x1266
+  __TEXT.__unwind_info: 0xe0
   __DATA_CONST.__cfstring: 0x640
-  __DATA_CONST.__auth_got: 0x390
+  __DATA_CONST.__auth_got: 0x398
   __DATA_CONST.__got: 0xe0
   __DATA_CONST.__auth_ptr: 0x10
   __DATA.__data: 0x70

   - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /System/Library/Frameworks/SystemConfiguration.framework/Versions/A/SystemConfiguration
   - /usr/lib/libSystem.B.dylib
-  Functions: 25
-  Symbols:   164
-  CStrings:  179
+  Functions: 28
+  Symbols:   165
+  CStrings:  180
 
Symbols:
+ _CFStringCompare
CStrings:
+ "%s: cross-origin redirection denied"
```
