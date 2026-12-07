## PosterFoundation

> `/System/Library/PrivateFrameworks/PosterFoundation.framework/Versions/A/PosterFoundation`

```diff

 355.3.12.0.0
-  __TEXT.__text: 0x48cd4
-  __TEXT.__objc_methlist: 0x3558
-  __TEXT.__const: 0x1e6
-  __TEXT.__cstring: 0x4610
-  __TEXT.__oslogstring: 0x3ff6
-  __TEXT.__gcc_except_tab: 0xe68
-  __TEXT.__unwind_info: 0x1b90
+  __TEXT.__text: 0x4b7ac
+  __TEXT.__objc_methlist: 0x35b8
+  __TEXT.__const: 0x266
+  __TEXT.__cstring: 0x4c41
+  __TEXT.__oslogstring: 0x4217
+  __TEXT.__gcc_except_tab: 0xf1c
+  __TEXT.__unwind_info: 0x1c28
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x6d8
+  __DATA_CONST.__const: 0x6f8
   __DATA_CONST.__objc_classlist: 0x1b8
   __DATA_CONST.__objc_catlist: 0x80
   __DATA_CONST.__objc_protolist: 0xb0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1f98
+  __DATA_CONST.__objc_selrefs: 0x2000
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x190
-  __DATA_CONST.__objc_arraydata: 0x258
-  __DATA_CONST.__got: 0x530
-  __AUTH_CONST.__const: 0x1920
-  __AUTH_CONST.__cfstring: 0x46c0
-  __AUTH_CONST.__objc_const: 0x86b0
-  __AUTH_CONST.__objc_arrayobj: 0x120
+  __DATA_CONST.__objc_arraydata: 0x270
+  __DATA_CONST.__got: 0x558
+  __AUTH_CONST.__const: 0x19a0
+  __AUTH_CONST.__cfstring: 0x4bc0
+  __AUTH_CONST.__objc_const: 0x86f0
+  __AUTH_CONST.__objc_arrayobj: 0x138
   __AUTH_CONST.__objc_intobj: 0x60
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__auth_got: 0x0
   __AUTH.__objc_data: 0x370
-  __DATA.__objc_ivar: 0x318
+  __DATA.__objc_ivar: 0x320
   __DATA.__data: 0x850
-  __DATA.__bss: 0xe8
+  __DATA.__bss: 0xf8
   __DATA_DIRTY.__objc_data: 0xdc0
   __DATA_DIRTY.__bss: 0x210
   __DATA_DIRTY.__common: 0xc

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 1848
-  Symbols:   3625
-  CStrings:  968
+  Functions: 1875
+  Symbols:   3679
+  CStrings:  1017
 
Symbols:
+ +[PFPosterPath _reportSandboxExtensionRejection:code:reason:]
+ +[PFSandboxExtendedURL _canonicalSandboxExtensionPathForURL:error:]
+ -[PFPosterArchiveManifest initWithDataRepresentation:error:]
+ -[PFPosterArchiver _setExtractionBudget:]
+ -[PFPosterArchiver _unarchiveWithErrorReportingHandler:manifest:error:]
+ -[PFPosterPath _canonicalSandboxExtensionURLForURL:error:]
+ -[PFPosterPath _hostStorageExtensionURL]
+ -[PFPosterPath _sandboxExtensionRootURL]
+ -[PFPosterPath _sandboxExtensionURL]
+ GCC_except_table106
+ GCC_except_table51
+ GCC_except_table52
+ _AAEntryACLBlobClear
+ _AAEntryXATBlobClear
+ _AAHeaderGetFieldUInt
+ _AAHeaderGetKeyIndex
+ _AAHeaderGetPayloadSize
+ _CFDataCreate
+ _CFSetAddValue
+ _CFSetContainsValue
+ _CFSetCreateMutable
+ _NSURLErrorKey
+ _NSURLFileResourceTypeRegular
+ _NSURLFileSizeKey
+ _OBJC_CLASS_$_NSCharacterSet
+ _OBJC_IVAR_$_PFPosterArchiver._extractionBudget
+ _OBJC_IVAR_$_PFSandboxExtendedURL._canonicalSandboxExtensionPath
+ _PFFileURLContainsOnlyFilesAndDirectories
+ _PFPosterArchiveManifestDictionaryWithData
+ _PFPosterArchiveManifestInvalidReason
+ _PFPosterArchiverDefaultExtractionBudget
+ _PFPosterArchiverExtractAppleArchiveData
+ _PFPosterArchiverExtractAppleArchiveStream
+ _PFPosterArchiverManifestMaximumSize
+ _PFPosterArchiverManifestSizeError
+ _PFRemoveItemAtURLRestoringOwnerAccess
+ _PFZipArchiveCopyDataToWriteDiskArchive
+ _SANDBOX_EXTENSION_CANONICAL
+ __PFFileURLContainsOnlyFilesAndDirectoriesError
+ __PFPosterArchiveManifestIsValidExtensionIdentifier.disallowedCharacters
+ __PFPosterArchiveManifestIsValidExtensionIdentifier.onceToken
+ __PFPosterArchiverExtractEntryMessageProc
+ __PFPosterArchiverExtractZip
+ __PFPosterArchiverExtractionContextAddDirectoryEntryPath
+ __PFPosterArchiverExtractionContextChargeEntry
+ __PFPosterArchiverExtractionContextError
+ __PFPosterArchiverExtractionContextRejectEntry
+ __PFPosterArchiverExtractionPathKeyCreate
+ __PFPosterArchiverUnsupportedArchiveError
+ ___71-[PFPosterArchiver _unarchiveWithErrorReportingHandler:manifest:error:]_block_invoke
+ ___71-[PFPosterArchiver _unarchiveWithErrorReportingHandler:manifest:error:]_block_invoke_2
+ ___PFPosterArchiverExtractAppleArchiveData_block_invoke
+ ____PFFileURLFirstEntryThatIsNotAFileOrDirectory_block_invoke
+ ____PFPosterArchiveManifestIsValidExtensionIdentifier_block_invoke
+ ___block_descriptor_40_e8_32bs_e19_B24?0"NSURL"8^16l
+ ___block_descriptor_48_e8_32s40r_e27_B24?0"NSURL"8"NSError"16l
+ ___block_descriptor_48_e8_32s40s_e19_B24?0"NSURL"8^16l
+ ___strlcpy_chk
+ _bzero
+ _chmod
+ _fcntl
+ _fts_close
+ _fts_open
+ _fts_read
+ _kCFTypeSetCallBacks
+ _lstat
+ _objc_msgSend$_canonicalSandboxExtensionPathForURL:error:
+ _objc_msgSend$_issueHostStorageSandboxExtensionTokenWithContext:
+ _objc_msgSend$_unarchiveWithErrorReportingHandler:manifest:error:
+ _objc_msgSend$characterSetWithCharactersInString:
+ _objc_msgSend$containerURL
+ _objc_msgSend$containsString:
+ _objc_msgSend$dictionaryWithObject:forKey:
+ _objc_msgSend$initWithDataRepresentation:error:
+ _objc_msgSend$invertedSet
+ _objc_msgSend$isAbsolutePath
+ _objc_msgSend$rangeOfCharacterFromSet:
- GCC_except_table101
- GCC_except_table48
- _OUTLINED_FUNCTION_42
- _OUTLINED_FUNCTION_43
- _OUTLINED_FUNCTION_44
- _OUTLINED_FUNCTION_45
- _OUTLINED_FUNCTION_46
- _OUTLINED_FUNCTION_47
- _OUTLINED_FUNCTION_48
- _OUTLINED_FUNCTION_49
- _PFAppleArchiveDecompressStream
- _SANDBOX_EXTENSION_DEFAULT
- __Z15PFUnarchiverZipP5NSURLS0_
- __Z15PFUnarchiverZipP6NSDataP5NSURL
- __Z15PFUnarchiverZipPKvmP5NSURL
- __Z15PFUnarchiverZipPKvmP5NSURLm
- __Z15PFUnarchiverZipiP5NSURL
- __Z15PFUnarchiverZipiP5NSURLm
- ___57-[PFPosterArchiver _unarchiveWithHandler:manifest:error:]_block_invoke_2
- ___65-[PFPosterArchiver unarchivePathAppleArchiveData:manifest:error:]_block_invoke_2
- ___block_descriptor_40_e8_32s_e15_B16?0"NSURL"8l
- _objc_msgSend$_unarchiveWithHandler:manifest:error:
- _objc_msgSend$initWithDataRepresentation:
CStrings:
+ "'%c'"
+ ".."
+ "/etc"
+ "/etc/"
+ "/private"
+ "/var"
+ "/var/"
+ "AppleArchive extraction failed: %{public}@"
+ "Archive contains an entry that isn't a file or directory, Unsupported archive: %{public}@"
+ "Archive entries add up to more than the total size limit of %llu bytes"
+ "Archive entries, at one per path component, are over the entry count limit of %llu"
+ "Archive entry of %llu bytes is over the entry size limit of %llu bytes"
+ "Archive entry of type %@ isn't a file or directory"
+ "Archive file entry has no data of its own"
+ "B24@?0@\"NSURL\"8^@16"
+ "Extraction failed (process %zd, close %d)"
+ "Failed to resolve URL with errno=%i."
+ "Manifest %@ is not a number"
+ "Manifest archiveVersion is missing, not a number or unsupported"
+ "Manifest configurationUUID is not a UUID string"
+ "Manifest extensionIdentifier is not a single path component"
+ "Manifest is not a dictionary"
+ "Manifest is too large, Unsupported archive: %{public}@"
+ "Manifest of %llu bytes is over the %llu byte limit"
+ "Manifest role is not a string"
+ "Sandbox extension path contains a symlink"
+ "Sandbox extension path could not be resolved"
+ "Sandbox extension path is not standardized"
+ "Sandbox extension path is outside its root"
+ "SandboxExtensionRejected: code=%lli URL=%{public}@ resolved=%{public}@ reason=%{public}@"
+ "SandboxExtensionRejected: code=%lli reason=%{public}@"
+ "URL contains a symlink."
+ "URL has a . or .. component."
+ "URL is not an absolute file URL."
+ "Unable to open the archive decoding stream"
+ "Unable to open the archive stream"
+ "Unable to open the decompression stream"
+ "Unable to open the extraction stream"
+ "Unable to remove placement URL %@: %{public}@"
+ "Unable to set F_SETNOSIGPIPE on the archive pipe: %{public}@"
+ "ZIP extraction failed"
+ "ZIP extraction failed: %{public}@"
+ "[%{public}@] no canonical path to issue sandbox extension for %{public}@"
+ "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789.-_"
+ "cannot extend access of %@ to %@ : %@ is a symlink"
+ "cannot extend access of %@ to %@ : failed to resolve %@"
+ "cannot extend access of %@ to %@ : failed to resolve %@ errno=%i"
+ "cannot extend access of %@ to %@ : failed to stat %@ errno=%i"
+ "cannot extend access of %@ to %@ outside of %@"
+ "cannot extend access of %@ to non-standardized %@"
- "B16@?0@\"NSURL\"8"
```
