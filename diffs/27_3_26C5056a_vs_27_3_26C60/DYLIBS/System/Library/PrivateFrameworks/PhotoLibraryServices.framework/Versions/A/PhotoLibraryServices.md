## PhotoLibraryServices

> `/System/Library/PrivateFrameworks/PhotoLibraryServices.framework/Versions/A/PhotoLibraryServices`

```diff

 921.0.104.0.0
-  __TEXT.__text: 0x7c3c2c
+  __TEXT.__text: 0x7c4354
   __TEXT.__objc_methlist: 0x450cc
   __TEXT.__const: 0x7360
   __TEXT.__dlopen_cstrs: 0x716

   __TEXT.__swift5_assocty: 0xd8
   __TEXT.__swift5_proto: 0xa4
   __TEXT.__swift5_types: 0x54
-  __TEXT.__cstring: 0x6c827
+  __TEXT.__cstring: 0x6c85b
   __TEXT.__swift5_capture: 0x188c
-  __TEXT.__oslogstring: 0x95041
+  __TEXT.__oslogstring: 0x9515d
   __TEXT.__swift5_mpenum: 0x10
-  __TEXT.__gcc_except_tab: 0x21b4c
+  __TEXT.__gcc_except_tab: 0x21b78
   __TEXT.__ustring: 0xa3a
   __TEXT.__unwind_info: 0x1acc0
   __TEXT.__eh_frame: 0x11c8

   __DATA_CONST.__objc_arraydata: 0x1ef8
   __DATA_CONST.__got: 0x5180
   __AUTH_CONST.__const: 0x1d4e0
-  __AUTH_CONST.__cfstring: 0x52b20
+  __AUTH_CONST.__cfstring: 0x52b40
   __AUTH_CONST.__objc_const: 0x705f8
   __AUTH_CONST.__weak_auth_got: 0x28
   __AUTH_CONST.__objc_intobj: 0x56a0

   - /usr/lib/swift/libswiftsimd.dylib
   Functions: 29345
   Symbols:   64059
-  CStrings:  21739
+  CStrings:  21743
 
Functions:
~ -[PLAssetsdResourceService updateInternalResourcePath:objectURI:sandboxExtension:reply:] : 1412 -> 1668
~ +[PLAssetsdResourceService(Internal) reconnectResource:atURL:error:] : 528 -> 784
~ _PLModelMigrationActionRegistration_27 : 2424 -> 2444
~ -[PLModelMigrationAction_RelocateUBFOriginalResourceTypes relocateResource:] : 3488 -> 4788
CStrings:
+ "%{public}sOpening %@ for reconnect failed with error %@"
+ "%{public}sRefusing to bind a resource to a path the client can't read"
+ "%{public}sRelocateUBFOriginalResourceTypes: skipping resource whose move would escape the library on asset %{public}@"
+ "%{public}sRelocateUBFOriginalResourceTypes: skipping resource with non-canonical asset uuid"
+ "Reconnect attempt failed because path is not a file"
- "%{public}sGet file size for %@ failed with error %@"
```
