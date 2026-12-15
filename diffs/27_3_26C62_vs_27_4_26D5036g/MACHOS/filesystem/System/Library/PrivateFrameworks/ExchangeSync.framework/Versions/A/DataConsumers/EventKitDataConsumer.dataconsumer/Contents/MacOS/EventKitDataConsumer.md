## EventKitDataConsumer

> `/System/Library/PrivateFrameworks/ExchangeSync.framework/Versions/A/DataConsumers/EventKitDataConsumer.dataconsumer/Contents/MacOS/EventKitDataConsumer`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__objc_classname`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_ivar`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-2080.300.51.0.0
-  __TEXT.__text: 0x153a8
+2080.400.21.0.0
+  __TEXT.__text: 0x16d3c
   __TEXT.__auth_stubs: 0x250
-  __TEXT.__objc_stubs: 0x5040
-  __TEXT.__objc_methlist: 0xa14
+  __TEXT.__objc_stubs: 0x5440
+  __TEXT.__objc_methlist: 0xaec
   __TEXT.__const: 0x1d8
-  __TEXT.__objc_methname: 0x46a3
-  __TEXT.__cstring: 0x1fd
+  __TEXT.__cstring: 0x252
   __TEXT.__objc_classname: 0xb3
-  __TEXT.__objc_methtype: 0x608
+  __TEXT.__objc_methname: 0x4a78
+  __TEXT.__objc_methtype: 0x64c
   __TEXT.__gcc_except_tab: 0x9c
-  __TEXT.__oslogstring: 0x2cf8
-  __TEXT.__unwind_info: 0x3d8
-  __DATA_CONST.__const: 0x1d0
-  __DATA_CONST.__cfstring: 0x340
+  __TEXT.__oslogstring: 0x2ed4
+  __TEXT.__unwind_info: 0x428
+  __DATA_CONST.__const: 0x230
+  __DATA_CONST.__cfstring: 0x3e0
   __DATA_CONST.__objc_classlist: 0x20
   __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8

   __DATA_CONST.__objc_superrefs: 0x10
   __DATA_CONST.__objc_intobj: 0x18
   __DATA_CONST.__auth_got: 0x138
-  __DATA_CONST.__got: 0x228
-  __DATA.__objc_const: 0xad0
-  __DATA.__objc_selrefs: 0x15c8
+  __DATA_CONST.__got: 0x240
+  __DATA.__objc_const: 0xae8
+  __DATA.__objc_selrefs: 0x16e0
   __DATA.__objc_ivar: 0x38
   __DATA.__objc_data: 0x140
   __DATA.__data: 0x1e0

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libicucore.A.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 262
-  Symbols:   128
-  CStrings:  999
+  Functions: 280
+  Symbols:   131
+  CStrings:  1052
 
Symbols:
+ _OBJC_CLASS_$_NSCharacterSet
+ _OBJC_CLASS_$_NSUUID
+ ___NSArray0__struct
CStrings:
+ ";"
+ "<"
+ ">"
+ "@"
+ "@\"NSString\"32@0:8@\"NSString\"16^@24"
+ "@32@0:8@16^@24"
+ "@40@0:8@16^@24@32"
+ "B16@?0@\"NSString\"8"
+ "B32@?0@\"EKAttendee\"8Q16^B24"
+ "EventKitDataConsumer: Calendar is on but there is no EKSource for %{public}@."
+ "EventKitDataConsumer: the EKSource for %{public}@ was replaced since it was set up."
+ "EventKitDataConsumer: the event store lists no sources; cannot tell whether the source for %{public}@ exists."
+ "Failed to remove delegate event source %{public}@: %{public}@ %ld"
+ "No delegate event source %{public}@ to remove."
+ "Removed delegate event source %{public}@."
+ "[%{public}@] push rolled back: reason=%{public}s items=%lu changeIDs=%ld-%ld externalID=%{private}@ domain=%{public}@ code=%ld error=%{private}@"
+ "[%{public}@] replay of a failed batch: %lu items, %lu failed"
+ "_addressesOfRoomLocation:named:"
+ "_delegateSourcesEventStore"
+ "_eventMatchingExternalId:inCalendar:"
+ "_isKeyedDelegateSource:"
+ "_location:namesTheRoomsInLocationOfEvent:properties:"
+ "_partsOfLocation:"
+ "_roomAddressOfLocationPart:name:"
+ "_wasOrganizedByUserWithProperties:"
+ "array"
+ "cleanupOrphanedDataSourceWithExistingAccounts:inEventStore:"
+ "clientStoreIsMissing"
+ "commit-failed"
+ "componentsSeparatedByString:"
+ "containsString:"
+ "delegateAccountKeyForSourceIdentifier:ownerAccountID:"
+ "delegateAccountKeyForSourceIdentifier:ownerAccountID:inEventStore:"
+ "indexOfObjectPassingTest:"
+ "initWithUUIDString:"
+ "isEqualToArray:"
+ "isOrganizer"
+ "isOrganizerSpecified"
+ "item-failed"
+ "lastObject"
+ "lowercaseString"
+ "n/a"
+ "objectAtIndexedSubscript:"
+ "participantType"
+ "rangeOfCharacterFromSet:"
+ "rangeOfString:"
+ "rangeOfString:options:"
+ "removeDelegateDataSourceForAccountKey:"
+ "removeDelegateDataSourceForAccountKey:inEventStore:"
+ "removeObjectAtIndex:"
+ "sortedArrayUsingSelector:"
+ "stringByTrimmingCharactersInSet:"
+ "substringToIndex:"
+ "substringWithRange:"
+ "whitespaceAndNewlineCharacterSet"
- "[%{public}@] %{public}@ commit of a %lu-item push failed, pushing each item alone: %{private}@"
- "[%{public}@] %{public}@ failed to save changeItem changes: %@"
```
