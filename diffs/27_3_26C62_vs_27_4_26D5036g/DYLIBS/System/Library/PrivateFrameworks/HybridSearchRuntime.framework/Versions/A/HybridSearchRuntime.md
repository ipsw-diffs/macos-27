## HybridSearchRuntime

> `/System/Library/PrivateFrameworks/HybridSearchRuntime.framework/Versions/A/HybridSearchRuntime`

### Sections with Same Size but Changed Content

- `__TEXT.__swift5_reflstr`

```diff

-73.16.1.0.1
-  __TEXT.__text: 0x2c04e4
+73.19.0.0.0
+  __TEXT.__text: 0x2c61b8
   __TEXT.__objc_methlist: 0x274
-  __TEXT.__const: 0xf1c8
-  __TEXT.__swift5_typeref: 0x63fc
-  __TEXT.__swift5_fieldmd: 0x2d20
-  __TEXT.__constg_swiftt: 0x3990
+  __TEXT.__const: 0xf308
+  __TEXT.__swift5_typeref: 0x651a
+  __TEXT.__swift5_fieldmd: 0x2d50
+  __TEXT.__constg_swiftt: 0x39e4
   __TEXT.__swift5_builtin: 0x1b8
   __TEXT.__swift5_reflstr: 0x2347
-  __TEXT.__swift5_assocty: 0xab0
+  __TEXT.__swift5_assocty: 0xaf0
   __TEXT.__swift5_protos: 0x7c
-  __TEXT.__swift5_proto: 0x600
-  __TEXT.__swift5_types: 0x450
-  __TEXT.__cstring: 0xfce2
-  __TEXT.__swift5_capture: 0x4dc4
-  __TEXT.__oslogstring: 0x78f2
+  __TEXT.__swift5_proto: 0x60c
+  __TEXT.__swift5_types: 0x45c
+  __TEXT.__cstring: 0x10132
+  __TEXT.__swift5_capture: 0x4dd8
+  __TEXT.__oslogstring: 0x7a92
   __TEXT.__swift5_mpenum: 0x80
-  __TEXT.__swift_as_entry: 0x14f0
-  __TEXT.__swift_as_ret: 0x1dfc
-  __TEXT.__swift_as_cont: 0x3d84
+  __TEXT.__swift_as_entry: 0x1514
+  __TEXT.__swift_as_ret: 0x1e40
+  __TEXT.__swift_as_cont: 0x3e24
   __TEXT.__swift5_types2: 0x8
   __TEXT.__swift5_acfuncs: 0x2f8
   __TEXT.__gcc_except_tab: 0x60
-  __TEXT.__unwind_info: 0xec70
-  __TEXT.__eh_frame: 0x2a298
+  __TEXT.__unwind_info: 0xeeb0
+  __TEXT.__eh_frame: 0x2a7d8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_classlist: 0xc0
   __DATA_CONST.__objc_protolist: 0x68
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1010
+  __DATA_CONST.__objc_selrefs: 0x1040
   __DATA_CONST.__objc_protorefs: 0x38
-  __DATA_CONST.__got: 0x1a68
-  __AUTH_CONST.__const: 0x11388
+  __DATA_CONST.__got: 0x1a88
+  __AUTH_CONST.__const: 0x11450
   __AUTH_CONST.__cfstring: 0x1a0
   __AUTH_CONST.__objc_const: 0x1f88
   __AUTH_CONST.__objc_intobj: 0x30
-  __AUTH_CONST.__auth_got: 0x2b98
+  __AUTH_CONST.__auth_got: 0x2ba8
   __AUTH.__objc_data: 0x150
-  __AUTH.__data: 0x18b0
-  __DATA.__data: 0x25e0
-  __DATA.__bss: 0x6120
+  __AUTH.__data: 0x1918
+  __DATA.__data: 0x2670
+  __DATA.__bss: 0x61a0
   __DATA.__common: 0x28
   __DATA_DIRTY.__objc_data: 0x1e0
   __DATA_DIRTY.__data: 0x39d0

   - /usr/lib/swift/libswift_DarwinFoundation1.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 15597
+  Functions: 15694
   Symbols:   291
-  CStrings:  1098
+  CStrings:  1117
 
CStrings:
+ "ALTER INDEX Documents_general_fts ON Documents_general ADD siriRecap_keypoints STRING FTS_ONLY;"
+ "ALTER INDEX Documents_general_fts ON Documents_general ADD siriRecap_summary STRING FTS_ONLY;"
+ "ALTER INDEX Documents_general_fts ON Documents_general ADD siriRecap_title STRING FTS_ONLY;"
+ "ALTER INDEX Documents_general_fts ON Documents_general ADD siriRecap_transcriptsText STRING FTS_ONLY;"
+ "ALTER TABLE Documents_general ADD siriRecap_captureIntervalEnd TIMESTAMP;"
+ "ALTER TABLE Documents_general ADD siriRecap_captureIntervalStart TIMESTAMP;"
+ "ALTER TABLE Documents_general ADD siriRecap_createdDate TIMESTAMP;"
+ "ALTER TABLE Documents_general ADD siriRecap_inferredLocationTags STRING[];"
+ "ALTER TABLE Documents_general ADD siriRecap_isSaved BOOL;"
+ "ALTER TABLE Documents_general ADD siriRecap_kind STRING;"
+ "ALTER TABLE Documents_general ADD siriRecap_modifiedDate TIMESTAMP;"
+ "ALTER TABLE Documents_general ADD siriRecap_sourceBundleIdentifier STRING;"
+ "SiriRecapSchematizer: cache hit with undecodable textContent - sourceItemUUID: %s, itemInstanceUUID: %s"
+ "SiriRecapSchematizer: cache miss - sourceItemUUID: %s, itemInstanceUUID: %s"
+ "SiriRecapSchematizer: cacheContentHash is nil - sourceItemUUID: %s, itemInstanceUUID: %s"
+ "Skipping SiriRecap %s: missing content or metaContent"
+ "Skipping SiriRecap %s: missing modifiedDate and createdDate"
+ "com.apple.GenerativeSearch.SiriRecapDonationStore"
+ "com.apple.SiriRecap"
```
