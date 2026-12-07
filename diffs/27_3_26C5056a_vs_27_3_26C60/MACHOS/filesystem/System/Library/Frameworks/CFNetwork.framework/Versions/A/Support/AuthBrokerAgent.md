## AuthBrokerAgent

> `/System/Library/Frameworks/CFNetwork.framework/Versions/A/Support/AuthBrokerAgent`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__got`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 3896.300.71.1.4
-  __TEXT.__text: 0x320c
-  __TEXT.__auth_stubs: 0x670
+  __TEXT.__text: 0x3180
+  __TEXT.__auth_stubs: 0x650
   __TEXT.__objc_stubs: 0x140
   __TEXT.__objc_methlist: 0x184
   __TEXT.__const: 0x80
-  __TEXT.__gcc_except_tab: 0x20c
-  __TEXT.__oslogstring: 0x4df
+  __TEXT.__gcc_except_tab: 0x204
+  __TEXT.__oslogstring: 0x534
   __TEXT.__cstring: 0x1d6
   __TEXT.__objc_methname: 0x25e
   __TEXT.__objc_classname: 0x63

   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x10
-  __DATA_CONST.__auth_got: 0x348
+  __DATA_CONST.__auth_got: 0x338
   __DATA_CONST.__got: 0x98
   __DATA.__objc_const: 0x318
   __DATA.__objc_selrefs: 0x110

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   Functions: 94
-  Symbols:   133
-  CStrings:  118
+  Symbols:   131
+  CStrings:  119
 
Symbols:
- _CFNetworkProxyCredentialGetCredential
- _CFURLCredentialStorageRemoveCredentialForProtectionSpace
CStrings:
+ "Ignoring inbound viable credential %{public}@"
+ "Not prompting for a request that carries a viable credential %{public}@"
- "Vetting credential %@ %{public}@"
```
