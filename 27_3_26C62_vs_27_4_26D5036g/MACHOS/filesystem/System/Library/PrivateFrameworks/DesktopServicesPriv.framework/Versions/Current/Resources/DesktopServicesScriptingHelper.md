## DesktopServicesScriptingHelper

> `/System/Library/PrivateFrameworks/DesktopServicesPriv.framework/Versions/Current/Resources/DesktopServicesScriptingHelper`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__const`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_ivar`
- `__DATA.__objc_data`
- `__DATA.__data`
- `__DATA.__thread_vars`

```diff

-1857.2.10.0.0
-  __TEXT.__text: 0x93d2c
+1857.2.11.0.0
+  __TEXT.__text: 0x94a24
   __TEXT.__auth_stubs: 0x1e40
-  __TEXT.__objc_stubs: 0x1ba0
+  __TEXT.__objc_stubs: 0x1c40
   __TEXT.__init_offsets: 0x8
-  __TEXT.__objc_methlist: 0x604
-  __TEXT.__gcc_except_tab: 0xc4b0
+  __TEXT.__objc_methlist: 0x624
+  __TEXT.__gcc_except_tab: 0xc634
   __TEXT.__const: 0x3430
-  __TEXT.__oslogstring: 0x3ba6
-  __TEXT.__cstring: 0x30f6
+  __TEXT.__oslogstring: 0x3bee
+  __TEXT.__cstring: 0x310b
   __TEXT.__objc_classname: 0xc7
-  __TEXT.__objc_methname: 0x18a6
-  __TEXT.__objc_methtype: 0x89f
+  __TEXT.__objc_methname: 0x18e6
+  __TEXT.__objc_methtype: 0x8d2
   __TEXT.__ustring: 0x8
-  __TEXT.__unwind_info: 0x4408
+  __TEXT.__unwind_info: 0x4460
   __DATA_CONST.__const: 0x29d8
-  __DATA_CONST.__cfstring: 0x1860
+  __DATA_CONST.__cfstring: 0x1880
   __DATA_CONST.__objc_classlist: 0x40
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x10

   __DATA_CONST.__objc_superrefs: 0x30
   __DATA_CONST.__objc_intobj: 0x60
   __DATA_CONST.__auth_got: 0xf38
-  __DATA_CONST.__got: 0x618
+  __DATA_CONST.__got: 0x600
   __DATA_CONST.__auth_ptr: 0x18
-  __DATA.__objc_const: 0xa18
-  __DATA.__objc_selrefs: 0x810
+  __DATA.__objc_const: 0xa28
+  __DATA.__objc_selrefs: 0x830
   __DATA.__objc_ivar: 0x5c
   __DATA.__objc_data: 0x280
   __DATA.__data: 0x2d0

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libfakelink.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 2386
-  Symbols:   774
-  CStrings:  1262
+  Functions: 2397
+  Symbols:   771
+  CStrings:  1270
 
Symbols:
+ _acl_get_fd_np
+ _acl_set_fd_np
+ _fchmod
+ _openat
- __ZNSt19bad_optional_accessD1Ev
- __ZTISt19bad_optional_access
- __ZTVSt19bad_optional_access
- _acl_get_link_np
- _acl_set_link_np
- _fchmodat
- _lchmod
CStrings:
+ "%{public}s default permissions on '%{public}@'"
+ ".Trashes/%@"
+ "Clearing"
+ "Failed to create the trash: %{public}@, error: %{public}@"
+ "Invalid folder name '%{public}@'"
+ "Unable to open directory %{public}@ error=%{errno}d"
+ "Unable to open home directory error=%{errno}d"
+ "Unable to read ACL on %{public}@ error=%{errno}d"
+ "_setTrashURL:"
+ "_trashURL"
+ "createTrash:forDomain:"
+ "numberWithUnsignedInt:"
+ "trashForDomainRoot:create:"
+ "trashURL"
+ "{optional<NSURL *>=\"\"(?=\"__null_state_\"c\"__val_\"@\"NSURL\")\"__engaged_\"B}"
+ "{optional<NSURL *>=(?=c@)B}28@0:8@16B24"
- "%{public}@ is owned by %d already."
- "Adding Default permissions to '%{public}@'"
- "Clearing default permissions of '%{public}@'"
- "Failed to remove ACLs for %@ errno=%{errno}d"
- "Unable to find directory %{public}@ error=%d"
- "_cachedSyncsTrash"
- "updateRootURLIfDetached"
- "{optional_bool=\"\"(?=\"__null_state_\"c\"__val_\"B)\"__engaged_\"B}"
```
