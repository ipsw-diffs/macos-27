## AppleMCTF

> `/System/Library/Video/Plug-Ins/AppleMCTF.bundle/Contents/MacOS/AppleMCTF`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__cstring`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

-913.71.1.0.0
-  __TEXT.__text: 0x88f18
+913.75.1.0.0
+  __TEXT.__text: 0x88f80
   __TEXT.__auth_stubs: 0xdc0
   __TEXT.__objc_stubs: 0x20
   __TEXT.__init_offsets: 0x4
Functions:
~ sub_260a8 : 3640 -> 3652
~ sub_75c80 -> sub_75c8c : 204 -> 216
~ sub_75d4c -> sub_75d64 : 240 -> 272
~ sub_75e5c -> sub_75e94 : 36 -> 52
~ sub_75e80 -> sub_75ec8 : 208 -> 240
CStrings:
+ "23:19:42"
+ "913.75.1"
+ "Dec  4 2026"
- "18:30:21"
- "913.71.1"
- "Nov 14 2026"
```
