## fsck_udf

> `/System/Library/Filesystems/udf.fs/Contents/Resources/fsck_udf`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__data`

```diff

-331.60.4.0.0
-  __TEXT.__text: 0x10eb0
-  __TEXT.__auth_stubs: 0x420
-  __TEXT.__init_offsets: 0x8
-  __TEXT.__gcc_except_tab: 0x600
-  __TEXT.__cstring: 0x3787
+331.80.5.0.0
+  __TEXT.__text: 0xf13c
+  __TEXT.__auth_stubs: 0x3d0
+  __TEXT.__init_offsets: 0x4
+  __TEXT.__cstring: 0x2342
   __TEXT.__const: 0x4f5c
-  __TEXT.__unwind_info: 0x6c8
+  __TEXT.__gcc_except_tab: 0x590
+  __TEXT.__unwind_info: 0x578
   __DATA_CONST.__const: 0x348
   __DATA_CONST.__cfstring: 0x180
-  __DATA_CONST.__auth_got: 0x218
+  __DATA_CONST.__auth_got: 0x1f0
   __DATA_CONST.__got: 0x50
   __DATA_CONST.__auth_ptr: 0x10
   __DATA.__data: 0x4ac
-  __DATA.__common: 0x98
+  __DATA.__common: 0x80
   __DATA.__bss: 0x30
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
-  Functions: 366
-  Symbols:   84
-  CStrings:  399
+  Functions: 295
+  Symbols:   79
+  CStrings:  231
 
Symbols:
- ___assert_rtn
- _asctime
- _fopen
- _strerror
- _time
CStrings:
- "\t I/O err=%d"
- "\t invalidPartMap=%d"
- "\t invalidTag=%d"
- "\t invalidVRSDesc=%d"
- "\nCurrent time: %s\n"
- "%s\n"
- "%s debug: %s\n"
- "%s: err=%d"
- "%s: packet remapped logBlkNum %u -> phyBlkNum %u (conv log %u to phy %u)"
- "(*srcUnicode & 0xFF00) == 0"
- "(adStop - adStart) % adSize == 0"
- "(flag != UDFAllocationTypeNotRecordedNotAllocated) || (numBytes < kUDFMaxSparseExtSizePlusOneSector)"
- "(flag == UDFAllocationTypeNotRecordedNotAllocated) || (numBytes < kUDFMaxExtSizePlusOneSector)"
- "*partRef == udfMount->physicalPartRef"
- "1. minReadRev=0x%X maxAllowed=0x%X"
- "2. udfVer=0x%X  maxAllowed=0x%X"
- "3. tagVer=0x%X  maxAllowed=0x%X"
- "AVDP found on %u (sectorSize=%u)"
- "AllocDesc.firstAllocDescAddr partRef %d, lglBlkNum %d, byteOff %d"
- "AlreadyExist"
- "Append"
- "ApplEntityId:\"%s\" implUse:%s"
- "Basic info for mount/probe:"
- "Change illegal track 1 start address 0x%lX to 0"
- "CheckAD"
- "CopySubStream"
- "Disc from this media has errors that prevent writes"
- "Extend"
- "FindLastSession: ReadDiscInfo returned %d"
- "FindLastSession: not an optical media"
- "Found LVD on %u"
- "Found PD on %u"
- "Found VDP on %u"
- "FreeExtent"
- "GetFileSetInfo failed"
- "GetFileSetInfo failed even when ignoring Microsoft FSD error"
- "GetMaxEmbedableBytes"
- "GetNumBytes"
- "GetPartRef"
- "GetRootDir fails"
- "GetUnusedTrailingBytes"
- "GetVal"
- "GetVatLvidInfo"
- "GoToNextEntry"
- "Going to the next VDS extent physicalBlkNum: %u  numBytes: %u"
- "Illegal packet length %u in Sparable Partition"
- "ImplEntityId:\"%s\" osClass:%d osId:%d implUse:%s"
- "Insert"
- "InsertionSort"
- "IsBottomLayerPartition"
- "L_EA + L_AD exceeds sector size\t ICB addr: %u"
- "LogicalToBottomPartLogical"
- "LogicalToPhysical"
- "Looping linked LVID extent (start at %u)"
- "Looping linked VDS extent (start at %u)"
- "Media packet size %u is different from packet size in Sparable Partition %u, force readonly mount"
- "Need more data to check CRC"
- "New drive speed=%d"
- "Number of partition maps in LVID (%d) does not match that in LVD (%d)"
- "Old drive speed=%d"
- "PD: par startPhysicalBlkNum: %u\tnumBlocks: %u"
- "Pack"
- "Partition %d size was %u"
- "PhysicalToLogical"
- "ProbeAndMount"
- "ReadBlock"
- "ReadDiscInfo"
- "ReadDiscInfo - %u tracks in %u sessions"
- "ReadFileFromAllocDesc"
- "ReadTrackInfo"
- "ReadVolDescSeqExt"
- "ReleaseBlock"
- "Remove"
- "Reserve"
- "Resize"
- "SearchAllocDesc"
- "Searching VRS sectorSize %u"
- "Searching session %u"
- "SetAllocDesc"
- "SetNumBytes"
- "SetVal"
- "Some buffers are not released!"
- "Sort"
- "Start searching VAT ICB from %u"
- "TagCRC error: expected: %u (%X), computed: %u (%X), crcLen: %u bytes"
- "TagCksum error: expected: %u (%X), computed: %u (%X), expected tagLoc: %u, found tagLoc: %u"
- "Track %u end address = %lu"
- "Track %u is blank"
- "Track %u is blank and is not the last track, treat as data track"
- "Track %u is data: S = %lu"
- "Track %u is not data"
- "Track %u last Recorded LBA: N = %lu"
- "Track %u last recorded address: N = %lu"
- "Try to set drive speed to %d"
- "UDFAllocDesc.cpp"
- "UDFBlock.cpp"
- "UDFCalcTagCkSum"
- "UDFCommonUtil.cpp"
- "UDFDiskStringToKernelString"
- "UDFFileNameConv.cpp"
- "UDFFindNextAEDAddr"
- "UDFGetPowerOfTwo"
- "UDFKernelStringToDiskStringList"
- "UDFMount.cpp"
- "UDFMount::ProbeAndMount fails"
- "UDFMount::ProbeAndMount succeeds"
- "UDFMount::ProbeAndMount(sectorSize %lu, sessionStartLBA %lu, sessionEndLBA %lu, lastRecordedLBA %lu, NWA %lu)"
- "UDFPartition.cpp"
- "UDFPartition.h"
- "UDFStream.cpp"
- "Unknown ICB strategy type: %d\t ICB addr: %d"
- "Unknown bp pointer"
- "VAT ICB %s %u"
- "VRS found %.5s at %lu"
- "VRS search terminated; searched sectors %lu through %u"
- "VRS terminated by I/O error %d"
- "VRS terminated by invalid VSD '%.5s'"
- "VarIterator.ReadCurEntry entry length exceeds stream length: byteOffset: %lld  curEntryLength: %u"
- "VarIterator.ReadCurEntry invalid entry: byteOffset: %lld  curEntryLength: %u"
- "VarIterator.ReadCurEntry overflowed while calculating byte range: byteOffset: %lld, curEntryLength: %u"
- "Verificationpolicy = %d"
- "Writing to POW partitions is not enabled yet, force a read-only mount"
- "Writing to Virtual Partition with page size larger than 4KB is not implemented yet"
- "Wrong implUseLen in FID Offset: %u FID.lenOfImplUse %u  lenOfFID: %u  fidSize: %u"
- "Wrong timestamp tv_sec: %ld  tv_nsec: %ld"
- "a+"
- "allocDesc != NULL"
- "allocDescStartBlockOffset <= blockOffset"
- "and is adjusted to %u"
- "cannot mount as read-write, force a read-only mount"
- "cdevvp != NULL"
- "curEntryIsInMem"
- "err != ENOERR || numContiguousBlocks == NULL || *numContiguousBlocks <= numBlocks"
- "err == EIO"
- "error == ENOERR"
- "error == ENOERR && newCapacity >= numItems"
- "false"
- "found on"
- "fromIndex <= numItems"
- "hasVirtualPart"
- "index < numItems"
- "index <= numItems"
- "lengthInBytes == 0"
- "logicalBlkNum != (uint32_t)-1"
- "logicalBlkNum == 0"
- "logicalByteOffset == 0 && numContiguousBytes % udfMount->sectorSize == 0"
- "malloc failed, %s"
- "n != 0 && UDFIsPowerOfTwo(n)"
- "not found until"
- "numBytes != 0"
- "numBytes != 0 && numBytes % 512 == 0"
- "numBytes < kUDFMaxSparseExtSizePlusOneSector"
- "partRef != udfMount->physicalPartRef && partRef == udfMount->virtualPartRef"
- "partType != kUDFPartTypeUnknown"
- "physicalBlkNum >= startPhysicalBlkNum && physicalBlkNum < startPhysicalBlkNum + numBlocks"
- "readdiscinfocmd=%lu\n"
- "readtrackinfocmd=%lu\n"
- "realpath failed, %s"
- "sizeof(struct UDFTag) + crcLen <= size"
- "trackInfo[%hu].dataLength=0x%hX"
- "trackInfo[%hu].fixedPacketSize=0x%lX"
- "trackInfo[%hu].freeBlocks=0x%lX"
- "trackInfo[%hu].lastRecordedAddress=0x%lX"
- "trackInfo[%hu].nextWritableAddress=0x%lX"
- "trackInfo[%hu].trackSize=0x%lX"
- "trackInfo[%hu].trackStartAddress=0x%lX"
- "useBufferCache"
- "utflen <= bufLen"
```
