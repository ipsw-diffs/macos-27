## MetadataUtilities

> `/System/Library/PrivateFrameworks/MetadataUtilities.framework/Versions/A/MetadataUtilities`

```diff

 2465.2.13.400.0
-  __TEXT.__text: 0x757ec
+  __TEXT.__text: 0x6eef8
   __TEXT.__objc_methlist: 0x494
-  __TEXT.__const: 0x5466
-  __TEXT.__cstring: 0x7f08
-  __TEXT.__oslogstring: 0x2018
+  __TEXT.__const: 0x53e6
+  __TEXT.__cstring: 0x7567
+  __TEXT.__oslogstring: 0x1db6
   __TEXT.__ustring: 0x9a
   __TEXT.__gcc_except_tab: 0x18
   __TEXT.__dlopen_cstrs: 0x54
-  __TEXT.__unwind_info: 0x1a50
+  __TEXT.__unwind_info: 0x18e0
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x2408
+  __DATA_CONST.__const: 0x2298
   __DATA_CONST.__objc_classlist: 0x58
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_selrefs: 0x410
   __DATA_CONST.__objc_superrefs: 0x58
   __DATA_CONST.__objc_arraydata: 0x370
   __DATA_CONST.__got: 0x170
-  __AUTH_CONST.__const: 0x14c8
-  __AUTH_CONST.__cfstring: 0x55c0
+  __AUTH_CONST.__const: 0x1458
+  __AUTH_CONST.__cfstring: 0x51a0
   __AUTH_CONST.__objc_const: 0x1178
   __AUTH_CONST.__weak_auth_got: 0x10
   __AUTH_CONST.__objc_dictobj: 0xf0
   __AUTH_CONST.__objc_intobj: 0x18
-  __AUTH_CONST.__auth_got: 0xe28
+  __AUTH_CONST.__auth_got: 0xde0
   __AUTH.__objc_data: 0x50
   __AUTH.__data: 0x58
   __AUTH.__thread_vars: 0x60
   __AUTH.__thread_bss: 0x38
   __DATA.__objc_ivar: 0x148
   __DATA.__data: 0x21ad4
-  __DATA.__bss: 0x384
-  __DATA.__common: 0x850
+  __DATA.__bss: 0x364
+  __DATA.__common: 0x40
   __DATA_DIRTY.__objc_data: 0x320
   __DATA_DIRTY.__data: 0x1b8
   __DATA_DIRTY.__bss: 0x398

   - /usr/lib/libicucore.A.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 1697
-  Symbols:   2286
-  CStrings:  1840
+  Functions: 1597
+  Symbols:   2213
+  CStrings:  1748
 
Symbols:
- _CFBitVectorCreateMutableCopy
- _CFStringGetRangeOfComposedCharactersAtIndex
- __ZL10burstLevelP7_MDTriey
- __ZL11containsKeyPvPhjjdPb
- __ZL11searchLevelP7_MDTrieyPKhjjjbbP20_MDTrieSearchContextPFvPvPhjjdPbE
- __ZL13addBurstLevelP7_MDTrieyy
- __ZL13enumerateNodeP7_MDTriemPcxPxbU13block_pointerFvPhjjdPbE
- __ZL14payloadCounterP7_MDTriey
- __ZL15cacheFileExistsiPc
- __ZL16__message_assertPKcz
- __ZL17writeToShadowTrieP7_MDTrie
- __ZL21addPayloadToContainerP7_MDTrieyPKhjjd
- __ZL25storage_array_FlushHeaderP15storage_array_t
- __ZL27storage_array_RestoreHeaderP15storage_array_tP6fd_objm
- __ZL8addLevelP7_MDTrieyPKhjjjd
- __ZN10MDTrieNode13removePayloadEj
- __ZN10MDTrieNode13updatePayloadEjd
- __ZN13MDTriePayload13removePayloadEj
- __ZN13MDTriePayload13updatePayloadEjd
- ___CSet
- ____ZL10createTrieiPciibb_block_invoke
- ____ZL10createTrieiPciibb_block_invoke_2
- ____ZL10createTrieiPciibb_block_invoke_3
- ___copyStringInsertingSpacesBetweenIdeographCharacters_block_invoke
- ___copyStringInsertingSpacesBetweenIdeographCharacters_block_invoke_2
- ___copy_helper_block_8_32r40r48r56r
- ___destroy_helper_block_8_32r40r48r56r
- ___indexAttributes_block_invoke
- ___onceCSetToken
- ___storageWindowDestroy_block_invoke
- __initWindow
- __moveWindowsInner
- __release_read_window
- __storageWindowsExpandBacking
- __storage_array_Expand
- __windowsGetPtr
- __windowsMapInit
- __windowsResolvePtr
- _availableArrayReaders
- _bit_vector_set
- _indexAttributes.gAttributes
- _indexAttributes.onceToken
- _newCharacterSetWithPattern
- _preprocessStringKey
- _pthread_rwlock_destroy
- _pthread_rwlock_init
- _setWindowsFreeRegion
- _storageWindowDestroyImmediate
- _storageWindowRelease
- _storageWindowSync
- _storageWindowsAlloc
- _storageWindowsClose
- _storageWindowsInit
- _storageWindowsSync
- _storageWindowsUnmap
- _storage_array_AllocOffsetFromEnd
- _storage_array_Close
- _storage_array_FdPtr
- _storage_array_HeaderRestore
- _storage_array_HeaderStore
- _storage_array_Init
- _storage_array_ReadInit
- _storage_array_ResolvePtr
- _storage_array_Sync
- _storage_array_ValidPtr
- _storage_array_dirtyRange
- _storeVInt64
- _strncat
- _u_isWhitespace
- _uset_close
- _uset_containsAllCodePoints
- _uset_openPattern
- _windowLock
CStrings:
- "%s.container"
- "%s.container.shadow"
- "%s.container.shadow took %f seconds"
- "%s.node"
- "%s.node.shadow"
- "%s.node.shadow took %f seconds"
- "%s.payload"
- "%s.payload.shadow"
- "%s.payload.shadow took %f seconds"
- "%s/%s.container"
- "%s/%s.container.shadow"
- "%s/%s.node"
- "%s/%s.node.shadow"
- "%s/%s.payload"
- "%s/%s.payload.shadow"
- "%s:%d: MDTrieCreate failed to allocate offset 0x%llx. hs:%lld es:%ld fd:%p sz:%lld fr:%lld c:%d ro:%d sm:%d um:%d os:%d"
- "%s:%d: _storageWindowsExpand %s error:%d"
- "%s:%d: copyFile error, src: %s, dst: %s"
- "%s:%d: ftruncate %s (%lld) error:%d"
- "%s:%d: ftruncate(%lld) growing size"
- "%s:%d: invalid storage_array data"
- "%s:%d: mmap(%p, offset: %llx, size: %ld) error:%d, fSize:%lld"
- "%s:%d: storage_array_Init - inFdPtr == NULL"
- "%s:%u: failed assertion '%s' %s mmap(%p, offset: %llx, size: %ld) error:%d, fSize:%lld"
- "%s:%u: failed assertion '%s' %s mmap(%p, offset: %llx, size: %lld) error:%d, fSize:%lld"
- "%s:%u: failed assertion '%s' %s offset: 0x%llx, freeRegion: 0x%llx"
- "%u:%@"
- "(1ull<<parentWindows->offset_shift) <= mapEnd-mapStart"
- "(offset_t)(intptr_t)ptr !=inOffset"
- "(window->mappedStart==0||window->mappedStart==mapStart)&&window->mappedMemory==((void*)0)"
- "2.1: %lld"
- "2: %lld"
- "3: %lld"
- "Deallocating window for stable mapping %p (%p %lld %lld) (%lld  %zu)"
- "MDTrie.cpp"
- "MDTrieCreate"
- "Memsize: %uKB %f%% used"
- "SpotlightCache delete failed with key %@, payload: %u"
- "SpotlightCache delete succeeded with key %@, payload: %u"
- "SpotlightCache insert failed with key %@, payload: %u"
- "SpotlightCache insert succeeded with key %@, payload: %u"
- "SpotlightCache lookup failed with key %@"
- "[[:Hani:][:Katakana:][:Hiragana:][:Katakana_Or_Hiragana:][\\u30FC]]"
- "_moveWindowsInner"
- "_storageWindowsExpandBacking"
- "bit_vector.h"
- "com.apple.Photos"
- "com.apple.SearchUITestApp"
- "com.apple.mail"
- "com.apple.mobilemail"
- "com.apple.mobileslideshow"
- "com.apple.reminders"
- "com.apple.spotlight.events"
- "inEntrySize"
- "inOffset==0 || inOffset < windows->_freeRegion"
- "inStartSize >= inStorage->_windows._freeRegion"
- "kMDContactKeywords"
- "kMDItemAlternateNames"
- "kMDItemEventFlightArrivalAirportCode"
- "kMDItemEventFlightArrivalAirportCountry"
- "kMDItemEventFlightArrivalAirportLocality"
- "kMDItemEventFlightArrivalAirportName"
- "kMDItemEventFlightCarrier"
- "kMDItemEventFlightCarrierCode"
- "kMDItemEventFlightDepartureAirportCode"
- "kMDItemEventFlightDepartureAirportCountry"
- "kMDItemEventFlightDepartureAirportLocality"
- "kMDItemEventFlightDepartureAirportName"
- "kMDItemEventFlightDesignator"
- "kMDItemEventHotelReservationForAddressCountry"
- "kMDItemEventHotelReservationForAddressLocality"
- "kMDItemEventHotelReservationForName"
- "kMDItemPhotosLocationKeywords"
- "kMDItemPhotosPeopleNames"
- "kMDItemVendorName"
- "key: %s%s, payload: %d, score: %f\n"
- "len < MDTRIE_MAX_KEY_LENGTH"
- "mapStart <= parentWindows->_size"
- "mmap (%p/%p) %p 0x%llx-0x%llx (0x%llx-0x%llx)"
- "newBV"
- "newCapacity > bv->capacity"
- "storage_array->_windows._size>= storage_array->_windows._freeRegion"
- "storage_array.c"
- "storage_array_HeaderRestore"
- "storage_array_Init"
- "storage_window.c"
- "unknown"
- "v32@?0{?=qq}8^B24"
- "vm_page_size < (uintptr_t)ptr"
- "windows->_size > (1<windows->offset_shift)"
- "windows->_size>(1ull<<windows->offset_shift) || windows->count <= 1"
- "writeToShadowTrie"
```
