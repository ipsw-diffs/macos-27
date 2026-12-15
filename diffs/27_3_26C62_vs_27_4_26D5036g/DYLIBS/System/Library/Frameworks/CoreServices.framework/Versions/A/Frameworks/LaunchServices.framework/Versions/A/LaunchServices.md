## LaunchServices

> `/System/Library/Frameworks/CoreServices.framework/Versions/A/Frameworks/LaunchServices.framework/Versions/A/LaunchServices`

```diff

-1517.2.6.0.0
-  __TEXT.__text: 0x250fdc
+1517.3.2.0.0
+  __TEXT.__text: 0x2521b4
   __TEXT.__lazy_helpers: 0xa8
-  __TEXT.__objc_methlist: 0xeedc
+  __TEXT.__objc_methlist: 0xeee4
   __TEXT.__const: 0xb08
-  __TEXT.__cstring: 0x3405e
-  __TEXT.__oslogstring: 0x22b6c
-  __TEXT.__gcc_except_tab: 0x34eb8
+  __TEXT.__cstring: 0x34157
+  __TEXT.__oslogstring: 0x22d73
+  __TEXT.__gcc_except_tab: 0x35074
   __TEXT.__ustring: 0x1be
   __TEXT.__dof_LSFSNode: 0x2b6
-  __TEXT.__unwind_info: 0x10350
+  __TEXT.__unwind_info: 0x10400
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x3f18
+  __DATA_CONST.__const: 0x3f58
   __DATA_CONST.__objc_classlist: 0x7a8
   __DATA_CONST.__objc_catlist: 0x88
   __DATA_CONST.__objc_protolist: 0x190
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x6f18
+  __DATA_CONST.__objc_selrefs: 0x6f30
   __DATA_CONST.__objc_protorefs: 0x98
   __DATA_CONST.__objc_superrefs: 0x638
   __DATA_CONST.__objc_arraydata: 0xa10
   __DATA_CONST.__got: 0xe40
-  __AUTH_CONST.__const: 0xac50
-  __AUTH_CONST.__cfstring: 0x1e300
-  __AUTH_CONST.__objc_const: 0x16728
+  __AUTH_CONST.__const: 0xac70
+  __AUTH_CONST.__cfstring: 0x1e340
+  __AUTH_CONST.__objc_const: 0x16738
   __AUTH_CONST.__weak_auth_got: 0x30
   __AUTH_CONST.__lazy_load_got: 0x10
   __AUTH_CONST.__objc_intobj: 0x738
   __AUTH_CONST.__objc_arrayobj: 0x138
   __AUTH_CONST.__objc_dictobj: 0x78
-  __AUTH_CONST.__auth_got: 0x1ed8
+  __AUTH_CONST.__auth_got: 0x1f08
   __AUTH.__objc_data: 0x3b60
   __AUTH.__data: 0x248
   __DATA.__objc_ivar: 0xc78
   __DATA.__data: 0x15ec
-  __DATA.__bss: 0x1a88
+  __DATA.__bss: 0x1a98
   __DATA.__common: 0x5
   __DATA_DIRTY.__objc_data: 0x1130
   __DATA_DIRTY.__data: 0x250

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
   - /usr/lib/system/libxpc.dylib
-  Functions: 11248
-  Symbols:   18925
-  CStrings:  8010
+  Functions: 11272
+  Symbols:   18962
+  CStrings:  8024
 
Symbols:
+ -[FSNode isExecutableModeFileMaskedByHFSType]
+ __LSServer_StartSelfRegistrationEventPublisher
+ __LSServer_SubmitSelfRegistrationEvent
+ __ZL30selfRegistrationEventPublisherv
+ __ZL51_FSNodeGetTypeCodeOfExtensionlessExecutableModeFileP6FSNodePj
+ __ZN14LaunchServices16SelfRegistration32LSSelfRegistrationEventPublisher11handleErrorEi
+ __ZN14LaunchServices16SelfRegistration32LSSelfRegistrationEventPublisher12handleActionE28xpc_event_publisher_action_ty
+ __ZN14LaunchServices16SelfRegistration32LSSelfRegistrationEventPublisher4fireEPU24objcproto13OS_xpc_object8NSObject
+ __ZN14LaunchServices16SelfRegistration32LSSelfRegistrationEventPublisher7deliverEPU24objcproto13OS_xpc_object8NSObject
+ __ZN14LaunchServices16SelfRegistration32LSSelfRegistrationEventPublisherC2EPKc
+ __ZNSt3__112__hash_tableIyNS_4hashIyEENS_8equal_toIyEENS_9allocatorIyEEE11__do_rehashILb1EEEvm
+ __ZNSt3__112__hash_tableIyNS_4hashIyEENS_8equal_toIyEENS_9allocatorIyEEE14__erase_uniqueIyEEmRKT_
+ __ZNSt3__112__hash_tableIyNS_4hashIyEENS_8equal_toIyEENS_9allocatorIyEEE4findIyEENS_15__hash_iteratorIPNS_11__hash_nodeIyPvEEEERKT_
+ __ZNSt3__112__hash_tableIyNS_4hashIyEENS_8equal_toIyEENS_9allocatorIyEEE5clearEv
+ __ZNSt3__112__hash_tableIyNS_4hashIyEENS_8equal_toIyEENS_9allocatorIyEEE5eraseENS_21__hash_const_iteratorIPNS_11__hash_nodeIyPvEEEE
+ __ZNSt3__112__hash_tableIyNS_4hashIyEENS_8equal_toIyEENS_9allocatorIyEEE6removeENS_21__hash_const_iteratorIPNS_11__hash_nodeIyPvEEEE
+ __ZNSt3__112__hash_tableIyNS_4hashIyEENS_8equal_toIyEENS_9allocatorIyEEE8__rehashILb1EEEvm
+ __ZNSt3__112__hash_tableIyNS_4hashIyEENS_8equal_toIyEENS_9allocatorIyEEED2Ev
+ __ZNSt3__16vectorIU8__strongPU24objcproto13OS_xpc_object8NSObjectNS_9allocatorIS4_EEE24__emplace_back_slow_pathIJRU8__strongKS3_EEEPS4_DpOT_
+ __ZNSt3__16vectorIU8__strongPU24objcproto13OS_xpc_object8NSObjectNS_9allocatorIS4_EEE9push_backB9nqn220106ERU8__strongKS3_
+ __ZZL30selfRegistrationEventPublishervE4once
+ __ZZL30selfRegistrationEventPublishervE9publisher
+ __ZZNSt3__112__hash_tableIyNS_4hashIyEENS_8equal_toIyEENS_9allocatorIyEEE16__emplace_uniqueB9nqn220106IJRKyEEENS_4pairINS_15__hash_iteratorIPNS_11__hash_nodeIyPvEEEEbEEDpOT_ENKUlSA_SA_E_clESA_SA_
+ ____ZL30selfRegistrationEventPublisherv_block_invoke
+ ____ZN14LaunchServices16SelfRegistration32LSSelfRegistrationEventPublisher4fireEPU24objcproto13OS_xpc_object8NSObject_block_invoke
+ ____ZN14LaunchServices16SelfRegistration32LSSelfRegistrationEventPublisherC2EPKc_block_invoke
+ ____ZN14LaunchServices16SelfRegistration32LSSelfRegistrationEventPublisherC2EPKc_block_invoke_2
+ ___block_descriptor_40_e39_v28?0I8Q12"NSObject<OS_xpc_object>"20l
+ ___block_descriptor_40_e8_v12?0i8l
+ ___block_descriptor_52_ea8_32s40s_e42_v24?0"LSDBExecutionContext"8"NSError"16l
+ _objc_msgSend$effectiveUserIdentifier
+ _objc_msgSend$isExecutableModeFileMaskedByHFSType
+ _objc_msgSend$requiresSecureCoding
+ _xpc_event_publisher_activate
+ _xpc_event_publisher_create
+ _xpc_event_publisher_fire
+ _xpc_event_publisher_set_error_handler
+ _xpc_event_publisher_set_handler
+ _xpc_strerror
- GCC_except_table132
- ___block_descriptor_48_ea8_32s40s_e42_v24?0"LSDBExecutionContext"8"NSError"16l
CStrings:
+ "Allowing trusted registration of %@ due to path"
+ "Failed to open %{private}@ because its type is resolvable but it cannot be resolved."
+ "LSSelfRegistrationEventPublisher *selfRegistrationEventPublisher()"
+ "LSSelfRegistrationEventPublisher.mm"
+ "Must call %s from within the system Launch Services daemon."
+ "Not allowing registration by AppSandbox-sandboxed process %ld"
+ "Not allowing trusted registration by sandboxed process %ld"
+ "UID"
+ "com.apple.launchservices.selfregistration"
+ "couldn't get ownership on %@: %@"
+ "event publisher for %{public}s failed: %{public}s"
+ "failed to fire %{public}s event for subscriber %llu: %{public}s"
+ "not allowing trusted registration of %@ in system session by process %ld"
+ "not allowing trusted registration without a URL in system session by process %ld"
+ "v28@?0I8Q12@\"NSObject<OS_xpc_object>\"20"
- "Allowing trusted registration of %@"
```
