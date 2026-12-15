## AppSSO

> `/System/Library/PrivateFrameworks/AppSSO.framework/Versions/A/AppSSO`

```diff

-643.60.14.0.0
-  __TEXT.__text: 0x3350c
-  __TEXT.__objc_methlist: 0x1d54
-  __TEXT.__const: 0x168
-  __TEXT.__gcc_except_tab: 0x1c40
-  __TEXT.__oslogstring: 0x57c5
-  __TEXT.__cstring: 0x3c24
+643.80.6.0.0
+  __TEXT.__text: 0x35c18
+  __TEXT.__objc_methlist: 0x1ddc
+  __TEXT.__const: 0x1c0
+  __TEXT.__gcc_except_tab: 0x1be0
+  __TEXT.__cstring: 0x3f84
+  __TEXT.__oslogstring: 0x5da0
   __TEXT.__dlopen_cstrs: 0x7b6
-  __TEXT.__unwind_info: 0x1578
+  __TEXT.__unwind_info: 0x1608
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_classlist: 0xc0
   __DATA_CONST.__objc_protolist: 0x98
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1448
+  __DATA_CONST.__objc_selrefs: 0x1500
   __DATA_CONST.__objc_protorefs: 0x38
   __DATA_CONST.__objc_superrefs: 0x88
   __DATA_CONST.__objc_arraydata: 0x28
-  __DATA_CONST.__got: 0x228
+  __DATA_CONST.__got: 0x258
   __AUTH_CONST.__const: 0x1130
-  __AUTH_CONST.__cfstring: 0x1520
+  __AUTH_CONST.__cfstring: 0x17c0
   __AUTH_CONST.__objc_const: 0x4a08
   __AUTH_CONST.__objc_intobj: 0x78
   __AUTH_CONST.__objc_arrayobj: 0x18

   - /System/Library/PrivateFrameworks/ViewBridge.framework/Versions/A/ViewBridge
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 1214
-  Symbols:   2112
-  CStrings:  806
+  Functions: 1252
+  Symbols:   2182
+  CStrings:  850
 
Symbols:
+ +[SOConfigurationHost _loadProfilesFromData:source:logFileError:]
+ +[SODDMConfigurationHost _prepareConfigurationDataVaultAtPath:attributes:discardUntrustedContents:error:]
+ +[SODDMConfigurationHost _prepareUserWritableConfigurationDataVaultAtPath:error:]
+ +[SODDMConfigurationHost _prepareUserWritableConfigurationDataVaultNamed:inDirectory:path:error:]
+ +[SODDMConfigurationHost _sealPinnedConfigurationDirectory:named:inDirectory:path:error:]
+ +[SODDMConfigurationHost _setAsideUntrustedConfigurationDataVaultNamed:inDirectory:]
+ -[SOConfigurationHost _isSystemConfigurationPath:]
+ -[SOConfigurationHost _userProfilesFromConfigFile:logFileError:]
+ -[SODDMConfigurationHost _dictionaryFromSealedConfigurationDirectory:fileName:untrusted:error:]
+ -[SODDMConfigurationHost _isSystemConfigurationDirectory:]
+ GCC_except_table44
+ GCC_except_table60
+ GCC_except_table66
+ _NSCocoaErrorDomain
+ _NSLocalizedDescriptionKey
+ _NSPOSIXErrorDomain
+ _NSUnderlyingErrorKey
+ _OBJC_CLASS_$_NSFileHandle
+ _OBJC_CLASS_$_NSUUID
+ _SODirectoryDescriptorIsDataVault
+ _SOOpenDirectoryWithoutUserSymlinks
+ _SOOpenSealedConfigurationDirectory
+ _SOPOSIXError
+ _SOPurgeDirectoryContents
+ _SOReadFileFromSealedConfigurationDirectory
+ _SORemoveDirectoryEntry
+ _SOSetEntryAttributes
+ _SOUnlockEntry
+ _SOWriteFileToSealedConfigurationDirectory
+ __OBJC_$_CLASS_METHODS_SODDMConfigurationHost
+ _close
+ _closedir
+ _fcntl
+ _fdopendir
+ _fgetxattr
+ _fsetattrlist
+ _fstat
+ _fstatat
+ _fsync
+ _mkdirat
+ _objc_msgSend$UUID
+ _objc_msgSend$UUIDString
+ _objc_msgSend$_dictionaryFromSealedConfigurationDirectory:fileName:untrusted:error:
+ _objc_msgSend$_isSystemConfigurationDirectory:
+ _objc_msgSend$_isSystemConfigurationPath:
+ _objc_msgSend$_loadProfilesFromData:source:logFileError:
+ _objc_msgSend$_prepareConfigurationDataVaultAtPath:attributes:discardUntrustedContents:error:
+ _objc_msgSend$_prepareUserWritableConfigurationDataVaultAtPath:error:
+ _objc_msgSend$_prepareUserWritableConfigurationDataVaultNamed:inDirectory:path:error:
+ _objc_msgSend$_sealPinnedConfigurationDirectory:named:inDirectory:path:error:
+ _objc_msgSend$_setAsideUntrustedConfigurationDataVaultNamed:inDirectory:
+ _objc_msgSend$_userProfilesFromConfigFile:logFileError:
+ _objc_msgSend$bytes
+ _objc_msgSend$dataWithBytes:length:
+ _objc_msgSend$fileSystemRepresentation
+ _objc_msgSend$initWithFileDescriptor:closeOnDealloc:
+ _objc_msgSend$isAbsolutePath
+ _objc_msgSend$lastPathComponent
+ _objc_msgSend$pathComponents
+ _objc_msgSend$propertyListWithData:options:format:error:
+ _objc_msgSend$readDataToEndOfFileAndReturnError:
+ _objc_msgSend$replaceObjectsInRange:withObjectsFromArray:
+ _objc_msgSend$stringWithFileSystemRepresentation:length:
+ _open
+ _openat
+ _readdir
+ _readlinkat
+ _renameat
+ _setattrlistat
+ _snprintf
+ _strlen
+ _unlinkat
+ _write
- GCC_except_table46
- GCC_except_table54
- GCC_except_table63
CStrings:
+ "%@ is not a regular file"
+ "%@ is not a sealed configuration data vault"
+ "%s/%s"
+ "+[SODDMConfigurationHost _prepareConfigurationDataVaultAtPath:attributes:discardUntrustedContents:error:]"
+ "."
+ ".%@.%@"
+ ".."
+ ".untrusted-%@"
+ "/"
+ "DDM configuration directory is not data-vault protected, ignoring: %{public}@"
+ "Refusing user DDM configuration: directory is not data-vault protected: %{public}@"
+ "Refusing user SSO configuration: directory is not data-vault protected: %{public}@"
+ "com.apple.rootless"
+ "configuration directory changed before it could be sealed"
+ "configuration directory changed while it was being sealed"
+ "configuration directory exists without data-vault protection; discarding its contents before sealing: %{public}@"
+ "configuration directory is nested too deeply to purge"
+ "configuration directory is not a plain directory owned by the current user; not sealing it: %{public}@"
+ "configuration directory path is not a directory; removing it: %{public}@"
+ "configuration directory path is not absolute"
+ "configuration directory path is not absolute: %{public}@"
+ "configuration directory was replaced while it was being sealed: %{public}@"
+ "configuration file is not a dictionary"
+ "failed to check %@: %s"
+ "failed to check the configuration directory at %{public}@: %{public}s"
+ "failed to create %@: %s"
+ "failed to create configuration directory at %{public}@: %{public}s"
+ "failed to create the parent of the configuration directory at %{public}@: %{public}@"
+ "failed to empty the new configuration data vault"
+ "failed to empty the new data vault at %{public}@"
+ "failed to move an unemptied configuration data vault aside: %{public}s"
+ "failed to open %@: %s"
+ "failed to open a configuration directory to purge it: %{public}s"
+ "failed to open the parent of the configuration directory without following a symlink: %{public}@: %{public}s"
+ "failed to parse config at %{private}@, error: %{public}@"
+ "failed to remove %{public}s from a configuration directory: %{public}s"
+ "failed to remove the untrusted configuration directory"
+ "failed to resolve the cache file for the current user"
+ "failed to resolve the configuration directory for the current user"
+ "failed to resolve the configuration directory to seal it"
+ "failed to resolve the configuration directory to seal it: %{public}@"
+ "failed to resolve the configuration file for the current user"
+ "failed to write %@: %s"
+ "refusing to follow a symlink that is not owned by root: %{public}s"
```
