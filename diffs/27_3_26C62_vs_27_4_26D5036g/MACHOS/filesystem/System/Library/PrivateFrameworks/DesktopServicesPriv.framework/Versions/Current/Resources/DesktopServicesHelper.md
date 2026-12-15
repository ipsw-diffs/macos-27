## DesktopServicesHelper

> `/System/Library/PrivateFrameworks/DesktopServicesPriv.framework/Versions/Current/Resources/DesktopServicesHelper`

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
-  __TEXT.__text: 0x94350
+1857.2.11.0.0
+  __TEXT.__text: 0x95048
   __TEXT.__auth_stubs: 0x1e20
-  __TEXT.__objc_stubs: 0x1c40
+  __TEXT.__objc_stubs: 0x1ce0
   __TEXT.__init_offsets: 0x8
-  __TEXT.__objc_methlist: 0x604
-  __TEXT.__gcc_except_tab: 0xc56c
+  __TEXT.__objc_methlist: 0x624
+  __TEXT.__gcc_except_tab: 0xc6f0
   __TEXT.__const: 0x3430
-  __TEXT.__oslogstring: 0x3c7b
-  __TEXT.__cstring: 0x31a8
+  __TEXT.__oslogstring: 0x3cc3
+  __TEXT.__cstring: 0x31bd
   __TEXT.__objc_classname: 0xc7
-  __TEXT.__objc_methname: 0x193a
-  __TEXT.__objc_methtype: 0x89f
+  __TEXT.__objc_methname: 0x197a
+  __TEXT.__objc_methtype: 0x8d2
   __TEXT.__ustring: 0x8
-  __TEXT.__unwind_info: 0x4448
+  __TEXT.__unwind_info: 0x4498
   __DATA_CONST.__const: 0x29d8
-  __DATA_CONST.__cfstring: 0x1880
+  __DATA_CONST.__cfstring: 0x18a0
   __DATA_CONST.__objc_classlist: 0x40
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x10

   __DATA_CONST.__objc_superrefs: 0x30
   __DATA_CONST.__objc_intobj: 0x60
   __DATA_CONST.__auth_got: 0xf28
-  __DATA_CONST.__got: 0x610
+  __DATA_CONST.__got: 0x5f8
   __DATA_CONST.__auth_ptr: 0x18
-  __DATA.__objc_const: 0xa18
-  __DATA.__objc_selrefs: 0x838
+  __DATA.__objc_const: 0xa28
+  __DATA.__objc_selrefs: 0x858
   __DATA.__objc_ivar: 0x5c
   __DATA.__objc_data: 0x280
   __DATA.__data: 0x2d0

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libfakelink.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 2390
-  Symbols:   693
-  CStrings:  1277
+  Functions: 2401
+  Symbols:   690
+  CStrings:  1285
 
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
