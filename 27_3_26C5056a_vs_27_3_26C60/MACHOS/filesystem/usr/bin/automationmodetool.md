## automationmodetool

> `/usr/bin/automationmodetool`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__const`
- `__DATA.__objc_selrefs`

```diff

-37.1.0.0.0
-  __TEXT.__text: 0x94c
-  __TEXT.__auth_stubs: 0x1b0
+38.0.0.0.0
+  __TEXT.__text: 0xac8
+  __TEXT.__auth_stubs: 0x1c0
   __TEXT.__objc_stubs: 0x180
   __TEXT.__const: 0x10
-  __TEXT.__cstring: 0x50c
+  __TEXT.__cstring: 0x560
   __TEXT.__objc_methname: 0xac
-  __TEXT.__unwind_info: 0x88
+  __TEXT.__unwind_info: 0x90
   __DATA_CONST.__const: 0xc0
-  __DATA_CONST.__cfstring: 0xa0
+  __DATA_CONST.__cfstring: 0xc0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__auth_got: 0xe0
-  __DATA_CONST.__got: 0x28
+  __DATA_CONST.__auth_got: 0xe8
+  __DATA_CONST.__got: 0x30
   __DATA.__objc_selrefs: 0x60
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/Foundation.framework/Versions/C/Foundation
   - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /System/Library/PrivateFrameworks/AutomationMode.framework/Versions/A/AutomationMode
+  - /System/Library/PrivateFrameworks/TCC.framework/Versions/A/TCC
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 11
-  Symbols:   37
-  CStrings:  44
+  Functions: 13
+  Symbols:   39
+  CStrings:  47
 
Symbols:
+ _kTCCServiceAccessibility
+ _tcc_authorization_preflight
CStrings:
+ "%s\n\n"
+ "--non-interactive"
+ "--non-interactive requires that Accessibility access has been granted.\n"
+ "Enter the password for user '%@': "
- "[Internal] Enter the password for user '%@': "
```
