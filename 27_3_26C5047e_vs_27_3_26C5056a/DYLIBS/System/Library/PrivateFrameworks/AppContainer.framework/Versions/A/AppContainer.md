## AppContainer

> `/System/Library/PrivateFrameworks/AppContainer.framework/Versions/A/AppContainer`

```diff

-840.60.1.0.1
-  __TEXT.__text: 0xf438
-  __TEXT.__objc_methlist: 0x7cc
-  __TEXT.__const: 0xb0
-  __TEXT.__cstring: 0x11a3
+840.61.2.0.0
+  __TEXT.__text: 0xfad8
+  __TEXT.__objc_methlist: 0x7e4
+  __TEXT.__const: 0xa8
+  __TEXT.__cstring: 0x129b
   __TEXT.__gcc_except_tab: 0xec
   __TEXT.__oslogstring: 0x8f7
-  __TEXT.__unwind_info: 0x4c0
+  __TEXT.__unwind_info: 0x4c8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x7c0
-  __DATA_CONST.__objc_superrefs: 0x20
+  __DATA_CONST.__objc_selrefs: 0x7d8
+  __DATA_CONST.__objc_superrefs: 0x48
   __DATA_CONST.__got: 0x1b0
   __AUTH_CONST.__const: 0x720
-  __AUTH_CONST.__cfstring: 0x1400
-  __AUTH_CONST.__objc_const: 0xb30
+  __AUTH_CONST.__cfstring: 0x14a0
+  __AUTH_CONST.__objc_const: 0xb70
   __AUTH_CONST.__objc_intobj: 0x30
   __AUTH_CONST.__auth_got: 0x0
   __AUTH.__objc_data: 0x140
-  __DATA.__objc_ivar: 0x70
+  __DATA.__objc_ivar: 0x74
   __DATA.__data: 0x61
   __DATA.__bss: 0x40
   __DATA_DIRTY.__objc_data: 0x1e0

   - /System/Library/PrivateFrameworks/SecCodeWrapper.framework/Versions/A/SecCodeWrapper
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 305
-  Symbols:   768
-  CStrings:  223
+  Functions: 307
+  Symbols:   777
+  CStrings:  228
 
Symbols:
+ +[ASBContainerAction actionMoveContentsOf:to:trusted:]
+ +[ASBContainerAction actionMoveFrom:to:trusted:]
+ +[ASBContainerAction actionSymlinkTo:as:trusted:]
+ +[ASBContainerAction actionUnlink:trusted:]
+ -[ASBContainerAction initWithTrusted:]
+ -[ASBContainerAction isTrusted]
+ -[ASBContainerActionMove initWithSourcePath:destinationPath:trusted:]
+ -[ASBContainerActionMoveContents initWithSourcePath:destinationPath:trusted:]
+ -[ASBContainerActionSymlink initWithTargetPath:linkPath:trusted:]
+ -[ASBContainerActionUnlink initWithPath:trusted:]
+ _OBJC_IVAR_$_ASBContainerAction._trusted
+ __OBJC_$_INSTANCE_VARIABLES_ASBContainerAction
+ __OBJC_$_PROP_LIST_ASBContainerAction
+ _mkdirat
+ _objc_msgSend$actionMoveContentsOf:to:trusted:
+ _objc_msgSend$actionMoveFrom:to:trusted:
+ _objc_msgSend$actionSymlinkTo:as:trusted:
+ _objc_msgSend$actionUnlink:trusted:
+ _objc_msgSend$characterAtIndex:
+ _objc_msgSend$initWithPath:trusted:
+ _objc_msgSend$initWithSourcePath:destinationPath:trusted:
+ _objc_msgSend$initWithTargetPath:linkPath:trusted:
+ _objc_msgSend$isTrusted
+ _openat
- +[ASBContainerAction actionMoveContentsOf:to:]
- +[ASBContainerAction actionMoveFrom:to:]
- +[ASBContainerAction actionSymlinkTo:as:]
- +[ASBContainerAction actionUnlink:]
- -[ASBContainerActionMove initWithSourcePath:destinationPath:]
- -[ASBContainerActionMoveContents initWithSourcePath:destinationPath:]
- -[ASBContainerActionSymlink initWithTargetPath:linkPath:]
- -[ASBContainerActionUnlink initWithPath:]
- _objc_msgSend$actionMoveContentsOf:to:
- _objc_msgSend$actionMoveFrom:to:
- _objc_msgSend$actionSymlinkTo:as:
- _objc_msgSend$actionUnlink:
- _objc_msgSend$initWithPath:
- _objc_msgSend$initWithSourcePath:destinationPath:
- _objc_msgSend$initWithTargetPath:linkPath:
CStrings:
+ "\"%@\" is not inside the container's data directory"
+ "makedirInDataDirectory: failed to create directory"
+ "makedirInDataDirectory: failed to open data directory"
+ "makedirInDataDirectory: openat(O_NOFOLLOW)"
+ "makedirInDataDirectory: openat(O_RESOLVE_BENEATH)"
```
