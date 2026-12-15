## mDNSResponder

> `/usr/sbin/mDNSResponder`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-3111.60.12.0.0
+3111.80.3.0.0
   __TEXT.__text: 0x106fa8
   __TEXT.__auth_stubs: 0x3000
   __TEXT.__objc_stubs: 0xf00
   __TEXT.__objc_methlist: 0x2a4
   __TEXT.__const: 0x15dc
-  __TEXT.__cstring: 0x18b67
+  __TEXT.__cstring: 0x18b66
   __TEXT.__gcc_except_tab: 0x3fc
   __TEXT.__oslogstring: 0x200c0
   __TEXT.__objc_classname: 0x5fe
CStrings:
+ "mDNSResponder-3111.80.3"
- "mDNSResponder-3111.60.12"
```
