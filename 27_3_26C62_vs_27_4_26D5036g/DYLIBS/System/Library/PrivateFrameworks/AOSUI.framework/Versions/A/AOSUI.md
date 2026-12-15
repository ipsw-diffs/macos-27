## AOSUI

> `/System/Library/PrivateFrameworks/AOSUI.framework/Versions/A/AOSUI`

```diff

-921.250.3.0.0
-  __TEXT.__text: 0x10ec50
+921.375.1.0.0
+  __TEXT.__text: 0x10f66c
   __TEXT.__objc_methlist: 0x10c9c
   __TEXT.__const: 0x2d8
-  __TEXT.__cstring: 0x12b92
-  __TEXT.__oslogstring: 0xce90
-  __TEXT.__gcc_except_tab: 0x17b4
+  __TEXT.__cstring: 0x12e5a
+  __TEXT.__oslogstring: 0xd2dc
+  __TEXT.__gcc_except_tab: 0x17c4
   __TEXT.__ustring: 0x132
   __TEXT.__dlopen_cstrs: 0x1f4
-  __TEXT.__unwind_info: 0x6178
+  __TEXT.__unwind_info: 0x61c0
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_superrefs: 0x478
   __DATA_CONST.__objc_arraydata: 0x108
   __DATA_CONST.__got: 0x18a8
-  __AUTH_CONST.__const: 0x4350
+  __AUTH_CONST.__const: 0x4320
   __AUTH_CONST.__cfstring: 0xc920
   __AUTH_CONST.__objc_const: 0x2f410
   __AUTH_CONST.__objc_intobj: 0x60

   - /usr/lib/libDiagnosticMessagesClient.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 7282
-  Symbols:   14516
-  CStrings:  3322
+  Functions: 7300
+  Symbols:   14510
+  CStrings:  3348
 
Symbols:
- ___66-[MMMediaStreamService showLibraryUpdatingSheet:completionHander:]_block_invoke_2
- ___68-[MMMediaStreamService showDownloadOriginalsSheet:completionHander:]_block_invoke_3
- ___68-[MMMediaStreamService showDownloadOriginalsSheet:completionHander:]_block_invoke_4
- ___71-[MMMediaStreamService showDisableConfirmationSheet:completionHandler:]_block_invoke_2
- ___73-[MMMediaStreamService showNoAttachedPhotoLibrarySheet:completionHander:]_block_invoke_2
- ___block_descriptor_56_e8_32s40r48r_e5_v8?0l
CStrings:
+ "-[MMMediaStreamService preflightForSignoutWithWindow:]"
+ "-[MMMediaStreamService preflightForSignoutWithWindow:]_block_invoke_2"
+ "-[MMMediaStreamService showDisableConfirmationSheet:completionHandler:]_block_invoke"
+ "-[MMMediaStreamService showDisableConfirmationSheet:completionHandler:]_block_invoke_2"
+ "-[MMMediaStreamService showDownloadOriginalsSheet:completionHander:]_block_invoke"
+ "-[MMMediaStreamService showDownloadOriginalsSheet:completionHander:]_block_invoke_2"
+ "-[MMMediaStreamService showLibraryUpdatingSheet:completionHander:]_block_invoke"
+ "-[MMMediaStreamService showLibraryUpdatingSheet:completionHander:]_block_invoke_2"
+ "-[MMMediaStreamService showNoAttachedPhotoLibrarySheet:completionHander:]_block_invoke"
+ "[%s] Asset count unavailable, completing with didCancel %{BOOL}d."
+ "[%s] Cancel clicked, completing with didCancel YES."
+ "[%s] Cloud Photos is not enabled, completing with didCancel NO."
+ "[%s] Continue clicked, completing with didCancel YES."
+ "[%s] Delete from Mac clicked, presenting disable confirmation."
+ "[%s] Delete from Mac confirmed, completing with didCancel NO."
+ "[%s] Disable completed with didCancel %{BOOL}d."
+ "[%s] Download clicked without enough space (%lu bytes short), completing with didCancel YES."
+ "[%s] Download clicked, completing with didCancel YES and opening Photos settings."
+ "[%s] Learn More clicked, completing with didCancel YES."
+ "[%s] No library status, completing with didCancel YES."
+ "[%s] No parent window to present the disable sheet, canceling disable."
+ "[%s] Nothing to download, completing with didCancel NO."
+ "[%s] Presenting disable sheet on window %{public}@ (onlyHasThumbnails %{BOOL}d, libraryNotConnected %{BOOL}d)."
+ "[%s] Sheet stopped, completing with didCancel YES."
+ "[%s] Sign-out preflight returning shouldSignout %{BOOL}d."
+ "[%s] Starting sign-out preflight with window %{public}@."
+ "[%s] Turn Off clicked, presenting disable confirmation."
- "[%s] Cloud Photos is not enabled, no need to continue."
```
