## dyld

> `/usr/lib/dyld`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`

```diff
CStrings:
+ "@(#)VERSION:Darwin Ignition Sequence Version 1.0.0: Tue Nov 17 21:27:15 PST 2026; root:libignition-64~30713/libignition_core/RELEASE_ARM64E"
+ "Darwin Ignition Sequence Version 1.0.0: Tue Nov 17 21:27:15 PST 2026; root:libignition-64~30713/libignition_core/RELEASE_ARM64E"
- "@(#)VERSION:Darwin Ignition Sequence Version 1.0.0: Mon Nov  9 22:37:02 PST 2026; root:libignition-64~30610/libignition_core/RELEASE_ARM64E"
- "Darwin Ignition Sequence Version 1.0.0: Mon Nov  9 22:37:02 PST 2026; root:libignition-64~30610/libignition_core/RELEASE_ARM64E"
```
