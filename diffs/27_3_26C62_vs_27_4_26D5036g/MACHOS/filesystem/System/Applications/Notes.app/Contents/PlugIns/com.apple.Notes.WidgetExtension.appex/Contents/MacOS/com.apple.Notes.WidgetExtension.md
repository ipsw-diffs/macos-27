## com.apple.Notes.WidgetExtension

> `/System/Applications/Notes.app/Contents/PlugIns/com.apple.Notes.WidgetExtension.appex/Contents/MacOS/com.apple.Notes.WidgetExtension`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_entry`
- `__TEXT.__swift5_capture`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift_as_cont`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_data`

```diff

-3195.61.11.0.0
-  __TEXT.__text: 0x39a48
-  __TEXT.__auth_stubs: 0x15f0
-  __TEXT.__objc_stubs: 0xe80
+3195.81.1.0.0
+  __TEXT.__text: 0x3a264
+  __TEXT.__auth_stubs: 0x1600
+  __TEXT.__objc_stubs: 0xf00
   __TEXT.__objc_methlist: 0x944
   __TEXT.__objc_classname: 0x30f
   __TEXT.__objc_methtype: 0x408
-  __TEXT.__objc_methname: 0x19b5
-  __TEXT.__const: 0x1c84
+  __TEXT.__objc_methname: 0x1a00
+  __TEXT.__const: 0x1c74
   __TEXT.__gcc_except_tab: 0xfc
   __TEXT.__cstring: 0x65d
   __TEXT.__ustring: 0x4

   __TEXT.__swift5_types: 0x78
   __TEXT.__swift5_assocty: 0x1f8
   __TEXT.__swift5_entry: 0x8
-  __TEXT.__oslogstring: 0xce1
+  __TEXT.__oslogstring: 0xd4d
   __TEXT.__swift5_capture: 0x168
   __TEXT.__swift_as_entry: 0x20
   __TEXT.__swift_as_ret: 0x1c
   __TEXT.__swift5_protos: 0x4
   __TEXT.__swift_as_cont: 0x4
-  __TEXT.__unwind_info: 0xae8
-  __TEXT.__eh_frame: 0x420
+  __TEXT.__unwind_info: 0xb00
+  __TEXT.__eh_frame: 0x458
   __DATA_CONST.__const: 0x9e8
   __DATA_CONST.__cfstring: 0xa0
   __DATA_CONST.__objc_classlist: 0x70

   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x30
-  __DATA_CONST.__auth_got: 0xb08
-  __DATA_CONST.__got: 0x5d0
+  __DATA_CONST.__auth_got: 0xb10
+  __DATA_CONST.__got: 0x5d8
   __DATA_CONST.__auth_ptr: 0x710
   __DATA.__objc_const: 0x1600
-  __DATA.__objc_selrefs: 0x7e0
+  __DATA.__objc_selrefs: 0x800
   __DATA.__objc_ivar: 0x8
   __DATA.__objc_data: 0x380
-  __DATA.__data: 0x1d48
+  __DATA.__data: 0x1d50
   __DATA.__bss: 0x1400
   __DATA.__common: 0x28
   - /System/Library/Frameworks/AppIntents.framework/Versions/A/AppIntents

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 723
+  Functions: 728
   Symbols:   188
-  CStrings:  459
+  CStrings:  464
 
CStrings:
+ "Widget context has unexpected pending changes — rolling back {updated: %ld, inserted: %ld}"
+ "hasChanges"
+ "insertedObjects"
+ "rollback"
+ "suggestedThumbnailAttachmentIdentifier"
+ "updatedObjects"
- "updateThumbnailAttachmentIdentifier"
```
