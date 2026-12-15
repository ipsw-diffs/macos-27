## imklaunchagent

> `/System/Library/Frameworks/InputMethodKit.framework/Versions/Current/Resources/imklaunchagent`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-572.2.1.0.0
-  __TEXT.__text: 0x8354
-  __TEXT.__auth_stubs: 0x8b0
+572.3.1.0.0
+  __TEXT.__text: 0x84e4
+  __TEXT.__auth_stubs: 0x8e0
   __TEXT.__objc_stubs: 0xbe0
   __TEXT.__objc_methlist: 0x36c
   __TEXT.__const: 0xc8
   __TEXT.__gcc_except_tab: 0x4c
-  __TEXT.__cstring: 0x1165
+  __TEXT.__cstring: 0x1169
   __TEXT.__objc_methname: 0xaf6
   __TEXT.__objc_classname: 0xff
   __TEXT.__objc_methtype: 0x256
-  __TEXT.__oslogstring: 0xd86
-  __TEXT.__unwind_info: 0x388
+  __TEXT.__oslogstring: 0xe36
+  __TEXT.__unwind_info: 0x390
   __DATA_CONST.__const: 0x710
   __DATA_CONST.__cfstring: 0x960
   __DATA_CONST.__objc_classlist: 0x28

   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x18
   __DATA_CONST.__objc_intobj: 0x18
-  __DATA_CONST.__auth_got: 0x468
-  __DATA_CONST.__got: 0x118
+  __DATA_CONST.__auth_got: 0x480
+  __DATA_CONST.__got: 0x110
   __DATA.__objc_const: 0x6f0
   __DATA.__objc_selrefs: 0x3d8
   __DATA.__objc_ivar: 0x30

   - /System/Library/PrivateFrameworks/PlugInKit.framework/Versions/A/PlugInKit
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 203
-  Symbols:   183
-  CStrings:  358
+  Functions: 206
+  Symbols:   185
+  CStrings:  360
 
Symbols:
+ _CFURLCopyPathExtension
+ _CFURLGetFileSystemRepresentation
+ ___memcpy_chk
+ _lstat
+ _strcmp
+ _strrchr
- _CFURLCopyLastPathComponent
- _CFURLCopyResourcePropertyForKey
- _CFURLCreateCopyAppendingPathComponent
- _kCFURLFileResourceIdentifierKey
CStrings:
+ "ValidateInputMethodUrl: rejecting %{private}@, not a direct child of an Input Methods folder"
+ "ValidateInputMethodUrl: rejecting non-appex path for extension launch: %{private}@"
+ "appex"
- "."
```
