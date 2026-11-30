## AccessibilityFoundation

> `/System/Library/PrivateFrameworks/AccessibilitySupport.framework/Versions/A/Frameworks/AccessibilityFoundation.framework/Versions/A/AccessibilityFoundation`

```diff

-455.1.10.0.0
-  __TEXT.__text: 0x477c8
-  __TEXT.__objc_methlist: 0x6d2c
+455.1.12.0.0
+  __TEXT.__text: 0x47fa4
+  __TEXT.__objc_methlist: 0x6db4
   __TEXT.__const: 0x2c0
-  __TEXT.__cstring: 0x4dc2
+  __TEXT.__cstring: 0x4ea4
   __TEXT.__oslogstring: 0xec3
   __TEXT.__gcc_except_tab: 0x35c
   __TEXT.__dlopen_cstrs: 0x117
   __TEXT.__dof_Accessibi: 0x609
-  __TEXT.__unwind_info: 0x1e60
+  __TEXT.__unwind_info: 0x1e78
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x788
-  __DATA_CONST.__objc_classlist: 0x258
+  __DATA_CONST.__const: 0x7a8
+  __DATA_CONST.__objc_classlist: 0x260
   __DATA_CONST.__objc_catlist: 0x50
   __DATA_CONST.__objc_protolist: 0x68
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3ff8
-  __DATA_CONST.__objc_superrefs: 0x1c0
+  __DATA_CONST.__objc_selrefs: 0x4030
+  __DATA_CONST.__objc_superrefs: 0x1c8
   __DATA_CONST.__objc_arraydata: 0x88
-  __DATA_CONST.__got: 0x618
-  __AUTH_CONST.__const: 0x1150
-  __AUTH_CONST.__cfstring: 0x6a80
-  __AUTH_CONST.__objc_const: 0xb430
+  __DATA_CONST.__got: 0x628
+  __AUTH_CONST.__const: 0x1170
+  __AUTH_CONST.__cfstring: 0x6b80
+  __AUTH_CONST.__objc_const: 0xb5c0
   __AUTH_CONST.__objc_doubleobj: 0x40
   __AUTH_CONST.__objc_arrayobj: 0x90
   __AUTH_CONST.__objc_intobj: 0x1c8
   __AUTH_CONST.__auth_got: 0x0
-  __AUTH.__objc_data: 0x1568
+  __AUTH.__objc_data: 0x15b8
   __AUTH.__data: 0x60
-  __DATA.__objc_ivar: 0x3f0
+  __DATA.__objc_ivar: 0x404
   __DATA.__data: 0x540
   __DATA.__bss: 0x4c8
   __DATA_DIRTY.__objc_data: 0x208

   - /usr/lib/libicucore.A.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 2665
-  Symbols:   5602
-  CStrings:  1003
+  Functions: 2676
+  Symbols:   5636
+  CStrings:  1012
 
Symbols:
+ +[AXFRecentlyDeniedApplication _recentlyDeniedApplicationsFromPropertyList:now:]
+ +[AXFRecentlyDeniedApplication recentlyDeniedApplications]
+ -[AXFRecentlyDeniedApplication .cxx_destruct]
+ -[AXFRecentlyDeniedApplication _initWithPropertyList:]
+ -[AXFRecentlyDeniedApplication bundleIdentifier]
+ -[AXFRecentlyDeniedApplication description]
+ -[AXFRecentlyDeniedApplication displayName]
+ -[AXFRecentlyDeniedApplication lastDeniedDate]
+ -[AXFRecentlyDeniedApplication path]
+ -[AXFRecentlyDeniedApplication services]
+ _CFPreferencesAppSynchronize
+ _CFPreferencesCopyValue
+ _OBJC_CLASS_$_AXFRecentlyDeniedApplication
+ _OBJC_IVAR_$_AXFRecentlyDeniedApplication._bundleIdentifier
+ _OBJC_IVAR_$_AXFRecentlyDeniedApplication._displayName
+ _OBJC_IVAR_$_AXFRecentlyDeniedApplication._lastDeniedDate
+ _OBJC_IVAR_$_AXFRecentlyDeniedApplication._path
+ _OBJC_IVAR_$_AXFRecentlyDeniedApplication._services
+ _OBJC_METACLASS_$_AXFRecentlyDeniedApplication
+ __OBJC_$_CLASS_METHODS_AXFRecentlyDeniedApplication
+ __OBJC_$_INSTANCE_METHODS_AXFRecentlyDeniedApplication
+ __OBJC_$_INSTANCE_VARIABLES_AXFRecentlyDeniedApplication
+ __OBJC_$_PROP_LIST_AXFRecentlyDeniedApplication
+ __OBJC_CLASS_RO_$_AXFRecentlyDeniedApplication
+ __OBJC_METACLASS_RO_$_AXFRecentlyDeniedApplication
+ ___80+[AXFRecentlyDeniedApplication _recentlyDeniedApplicationsFromPropertyList:now:]_block_invoke
+ ___block_descriptor_32_e71_q24?0"AXFRecentlyDeniedApplication"8"AXFRecentlyDeniedApplication"16l
+ _kCFPreferencesAnyHost
+ _kCFPreferencesCurrentUser
+ _objc_msgSend$_initWithPropertyList:
+ _objc_msgSend$_recentlyDeniedApplicationsFromPropertyList:now:
+ _objc_msgSend$lastDeniedDate
+ _objc_msgSend$services
+ _objc_msgSend$sortWithOptions:usingComparator:
CStrings:
+ "<%@: %p services=%@ lastDenied=%@>"
+ "axAuthWarnRecentlyDeniedApplications"
+ "bundleIdentifier"
+ "com.apple.universalaccess"
+ "displayName"
+ "lastDeniedAt"
+ "path"
+ "q24@?0@\"AXFRecentlyDeniedApplication\"8@\"AXFRecentlyDeniedApplication\"16"
+ "services"
```
