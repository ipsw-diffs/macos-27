## GPUToolsDebugService

> `/System/Library/PrivateFrameworks/GPUToolsDeviceServices.framework/Versions/Current/XPCServices/GPUToolsDebugService.xpc/Contents/MacOS/GPUToolsDebugService`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__objc_classname`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__got`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-2027.2.5.0.0
-  __TEXT.__text: 0x42457c
+2027.3.1.0.0
+  __TEXT.__text: 0x4255ac
   __TEXT.__auth_stubs: 0x1a20
   __TEXT.__objc_stubs: 0xa900
   __TEXT.__init_offsets: 0x18
   __TEXT.__objc_methlist: 0xae7c
   __TEXT.__const: 0xbbb0
-  __TEXT.__cstring: 0x12e728
-  __TEXT.__objc_methname: 0x12c1b
-  __TEXT.__oslogstring: 0x173b
+  __TEXT.__cstring: 0x12e7b0
+  __TEXT.__objc_methname: 0x12ca2
+  __TEXT.__oslogstring: 0x1752
   __TEXT.__objc_classname: 0x18a3
-  __TEXT.__objc_methtype: 0xfc7a
+  __TEXT.__objc_methtype: 0xfe11
   __TEXT.__gcc_except_tab: 0xe424
   __TEXT.__ustring: 0x2a
-  __TEXT.__unwind_info: 0x8b78
+  __TEXT.__unwind_info: 0x8bf0
   __DATA_CONST.__const: 0x345440
   __DATA_CONST.__cfstring: 0xe2c0
   __DATA_CONST.__objc_classlist: 0x758

   __DATA_CONST.__auth_got: 0xd28
   __DATA_CONST.__got: 0x410
   __DATA_CONST.__auth_ptr: 0x30
-  __DATA.__objc_const: 0x17220
+  __DATA.__objc_const: 0x17240
   __DATA.__objc_selrefs: 0x41e0
-  __DATA.__objc_ivar: 0xfc0
+  __DATA.__objc_ivar: 0xfc4
   __DATA.__objc_data: 0x4970
   __DATA.__data: 0x3c0c0
   __DATA.__thread_vars: 0x60

   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 9124
-  Symbols:   3328
-  CStrings:  26868
+  Functions: 9156
+  Symbols:   3348
+  CStrings:  26872
 
Symbols:
+ _GTCoreIntervalTree_addNode
+ _GTCoreIntervalTree_alloc
+ _GTCoreIntervalTree_build
+ _GTCoreIntervalTree_finalize
+ _GTCoreIntervalTree_queryAll
+ _GTFenum_isCommandBufferEncodeWaitForEvent
+ _GTMTLGPUAddressResource_buildTree
+ _GTMTLGPUAddressResults_closestChild
+ _GTMTLGPUAddressResults_filterByType
+ _GTMTLGPUAddressResults_getBuffers
+ _GTMTLGPUAddressResults_getVisibleFunctionTables
+ _GTMTLGPUAddressResults_make
+ _GTMTLIndirectCommandResources_atFunctionIndex
+ _GTMTLIndirectCommandResources_computePipelineIdForUniqueIdentifier
+ _GTMTLIndirectCommandResources_depthStencilStateIdForUniqueIdentifier
+ _GTMTLIndirectCommandResources_make
+ _GTMTLIndirectCommandResources_renderPipelineIdForUniqueIdentifier
+ _GTMTLIndirectResourceArchive_convertResourceIdentifiers
+ _GTMTLIndirectResources_accelerationStructuresArray
+ _GTMTLIndirectResources_accelerationStructuresByKey
+ _GTMTLIndirectResources_computePipelineStatesArray
+ _GTMTLIndirectResources_computePipelineStatesByKey
+ _GTMTLIndirectResources_depthStencilStatesArray
+ _GTMTLIndirectResources_depthStencilStatesByKey
+ _GTMTLIndirectResources_intersectionFunctionTablesArray
+ _GTMTLIndirectResources_intersectionFunctionTablesByKey
+ _GTMTLIndirectResources_make
+ _GTMTLIndirectResources_makeWithArchive
+ _GTMTLIndirectResources_renderPipelineStatesArray
+ _GTMTLIndirectResources_renderPipelineStatesByKey
+ _GTMTLIndirectResources_resourcesForGPUVirtualAddress
+ _GTMTLIndirectResources_samplerStatesArray
+ _GTMTLIndirectResources_samplerStatesByKey
+ _GTMTLIndirectResources_tensorsArray
+ _GTMTLIndirectResources_tensorsByKey
+ _GTMTLIndirectResources_textureViewPoolsByResourceID
+ _GTMTLIndirectResources_texturesArray
+ _GTMTLIndirectResources_texturesByKey
+ _GTMTLIndirectResources_visibleFunctionTablesArray
+ _GTMTLIndirectResources_visibleFunctionTablesByKey
+ _GTMTLUniqueIdentifierResource_resourceForGPUResourceID
- _GTMTLGPUAddressResource_compare
- _GTMTLGPUAddressResource_resourceForGPUAddress
- _GTMTLGPUAddressResource_translateToResourceOffset
- _GTMTLIndirectResources_allResourcesByKey
- _GTMTLIndirectResources_computePipelineIdForUniqueIdentifier
- _GTMTLIndirectResources_depthStencilStateIdForUniqueIdentifier
- _GTMTLIndirectResources_optimize
- _GTMTLIndirectResources_optimizeByKey
- _GTMTLIndirectResources_renderPipelineIdForUniqueIdentifier
- _GTMTLIndirectResources_resourceForGPUAddress
- _GTMTLUniqueIdentifierResource_fillHashMap
- _GTMTLUniqueIdentifierResource_fillHashMapByKey
- _GTMTLUniqueIdentifierResource_resourceForGPUResourceIDWithType
- _GTSMMTLBuffer_gpuAddressArray
- _GTSMMTLComputePipelineState_uniqueIdentifierArray
- _GTSMMTLContext_getFunctionHandles
- _GTSMMTLContext_getIndirectCommandBuffers
- _GTSMMTLContext_indirectCommandBufferResources
- _GTSMMTLDepthStencilState_uniqueIdentifierArray
- _GTSMMTLPipelineState_sortIndirectResources
- _GTSMMTLRenderPipelineState_uniqueIdentifierArray
CStrings:
+ "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/GPUToolsDevice/GPUTools/GPUToolsDevice/data_source/GTDataSource_argumentBuffers.c:174"
+ "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/GPUToolsDevice/GPUTools/GPUToolsDevice/data_source/GTDataSource_argumentBuffers.c:202"
+ "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/GPUToolsDevice/GPUTools/GTMTLCapture/trackers/GTResourceBinding.m:159"
+ "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/GPUToolsDevice/GPUTools/GTMTLCapture/trackers/GTResourceBinding.m:3128"
+ "0xffffc0e9"
+ "0xffffc0ea"
+ "@24@0:8r^{GTMTLReplayDataSource=^{GTCaptureArchive}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{GTSMMTLContext}{GTMTLIndirectResources=^{GTCoreIntervalTree}^{GTCoreIntervalTree}^{GTSMMTLContext}Q^{GTMTLIndirectResourceArchive}}@^{GTMTLCaptureDescriptorInternal}^{GTTraceContext}{GTRange=QQ}{?={GTRange=QQ}{GTRange=QQ}{GTRange=QQ}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}}{?=^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_hash_t}^{apr_hash_t}^{apr_array_header_t}^{apr_array_header_t}}{GTError=Ii(?={?=***Q}{?=QQ*}{?=**}{?=QQ*})^{GTError}}^{GTMTLCaptureEnvironment}^vb1b1b1b1b1b59}16"
+ "BuildIndirectResources"
+ "Tr^{GTMTLReplayDataSource=^{GTCaptureArchive}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{GTSMMTLContext}{GTMTLIndirectResources=^{GTCoreIntervalTree}^{GTCoreIntervalTree}^{GTSMMTLContext}Q^{GTMTLIndirectResourceArchive}}@^{GTMTLCaptureDescriptorInternal}^{GTTraceContext}{GTRange=QQ}{?={GTRange=QQ}{GTRange=QQ}{GTRange=QQ}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}}{?=^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_hash_t}^{apr_hash_t}^{apr_array_header_t}^{apr_array_header_t}}{GTError=Ii(?={?=***Q}{?=QQ*}{?=**}{?=QQ*})^{GTError}}^{GTMTLCaptureEnvironment}^vb1b1b1b1b1b59},R,N,V_dataSource"
+ "^{GTMTLGPUAddressResults=Q^{apr_array_header_t}}"
+ "_gpuAddressResults"
+ "r^{GTMTLReplayDataSource=^{GTCaptureArchive}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{GTSMMTLContext}{GTMTLIndirectResources=^{GTCoreIntervalTree}^{GTCoreIntervalTree}^{GTSMMTLContext}Q^{GTMTLIndirectResourceArchive}}@^{GTMTLCaptureDescriptorInternal}^{GTTraceContext}{GTRange=QQ}{?={GTRange=QQ}{GTRange=QQ}{GTRange=QQ}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}}{?=^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_hash_t}^{apr_hash_t}^{apr_array_header_t}^{apr_array_header_t}}{GTError=Ii(?={?=***Q}{?=QQ*}{?=**}{?=QQ*})^{GTError}}^{GTMTLCaptureEnvironment}^vb1b1b1b1b1b59}"
+ "r^{GTMTLReplayDataSource=^{GTCaptureArchive}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{GTSMMTLContext}{GTMTLIndirectResources=^{GTCoreIntervalTree}^{GTCoreIntervalTree}^{GTSMMTLContext}Q^{GTMTLIndirectResourceArchive}}@^{GTMTLCaptureDescriptorInternal}^{GTTraceContext}{GTRange=QQ}{?={GTRange=QQ}{GTRange=QQ}{GTRange=QQ}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}}{?=^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_hash_t}^{apr_hash_t}^{apr_array_header_t}^{apr_array_header_t}}{GTError=Ii(?={?=***Q}{?=QQ*}{?=**}{?=QQ*})^{GTError}}^{GTMTLCaptureEnvironment}^vb1b1b1b1b1b59}16@0:8"
+ "v32@0:8^{IndirectCommand={?=Q{GTRange=QQ}{GTData=^vQ}}{GTMTLIndirectCommandEncoder=^{GTMTLIndirectCommandBufferDescriptor}QQQQQQQQQQQQQQQQQQQQQQQQQQ}{GTMTLIndirectCommandResources={GTMTLIndirectResources=^{GTCoreIntervalTree}^{GTCoreIntervalTree}^{GTSMMTLContext}Q^{GTMTLIndirectResourceArchive}}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{GTMTLGPUAddressResults}}*}16r^{GTTraceFunc=QICCCC[48c]}24"
+ "v40@0:8r^{IndirectCommand={?=Q{GTRange=QQ}{GTData=^vQ}}{GTMTLIndirectCommandEncoder=^{GTMTLIndirectCommandBufferDescriptor}QQQQQQQQQQQQQQQQQQQQQQQQQQ}{GTMTLIndirectCommandResources={GTMTLIndirectResources=^{GTCoreIntervalTree}^{GTCoreIntervalTree}^{GTSMMTLContext}Q^{GTMTLIndirectResourceArchive}}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{GTMTLGPUAddressResults}}*}16q24^{apr_hash_t=}32"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/GPUToolsDevice/GPUTools/GPUToolsDevice/data_source/GTDataSource_argumentBuffers.c:216"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/GPUToolsDevice/GPUTools/GTMTLCapture/trackers/GTResourceBinding.m:158"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/GPUToolsDevice/GPUTools/GTMTLCapture/trackers/GTResourceBinding.m:3013"
- "@24@0:8r^{GTMTLReplayDataSource=^{GTCaptureArchive}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{GTSMMTLContext}@^{GTMTLCaptureDescriptorInternal}^{GTTraceContext}{GTRange=QQ}{?={GTRange=QQ}{GTRange=QQ}{GTRange=QQ}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}}{?=^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_hash_t}^{apr_hash_t}^{apr_array_header_t}^{apr_array_header_t}}{GTError=Ii(?={?=***Q}{?=QQ*}{?=**}{?=QQ*})^{GTError}}^{GTMTLCaptureEnvironment}^vb1b1b1b1b1b59}16"
- "Tr^{GTMTLReplayDataSource=^{GTCaptureArchive}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{GTSMMTLContext}@^{GTMTLCaptureDescriptorInternal}^{GTTraceContext}{GTRange=QQ}{?={GTRange=QQ}{GTRange=QQ}{GTRange=QQ}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}}{?=^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_hash_t}^{apr_hash_t}^{apr_array_header_t}^{apr_array_header_t}}{GTError=Ii(?={?=***Q}{?=QQ*}{?=**}{?=QQ*})^{GTError}}^{GTMTLCaptureEnvironment}^vb1b1b1b1b1b59},R,N,V_dataSource"
- "kDYFEMTLCommandBuffer_computeCommandEncoderWithParallelExecution"
- "kDYFEMTLComputeCommandEncoder_dispatchBarrier"
- "r^{GTMTLReplayDataSource=^{GTCaptureArchive}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{GTSMMTLContext}@^{GTMTLCaptureDescriptorInternal}^{GTTraceContext}{GTRange=QQ}{?={GTRange=QQ}{GTRange=QQ}{GTRange=QQ}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}}{?=^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_hash_t}^{apr_hash_t}^{apr_array_header_t}^{apr_array_header_t}}{GTError=Ii(?={?=***Q}{?=QQ*}{?=**}{?=QQ*})^{GTError}}^{GTMTLCaptureEnvironment}^vb1b1b1b1b1b59}"
- "r^{GTMTLReplayDataSource=^{GTCaptureArchive}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{GTSMMTLContext}@^{GTMTLCaptureDescriptorInternal}^{GTTraceContext}{GTRange=QQ}{?={GTRange=QQ}{GTRange=QQ}{GTRange=QQ}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}}{?=^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_array_header_t}^{apr_hash_t}^{apr_hash_t}^{apr_array_header_t}^{apr_array_header_t}}{GTError=Ii(?={?=***Q}{?=QQ*}{?=**}{?=QQ*})^{GTError}}^{GTMTLCaptureEnvironment}^vb1b1b1b1b1b59}16@0:8"
- "v32@0:8^{IndirectCommand={?=Q{GTRange=QQ}{GTData=^vQ}}{GTMTLIndirectCommandEncoder=^{GTMTLIndirectCommandBufferDescriptor}QQQQQQQQQQQQQQQQQQQQQQQQQQ}{GTMTLIndirectResources=^{apr_array_header_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}C[7c]}*}16r^{GTTraceFunc=QICCCC[48c]}24"
- "v40@0:8r^{IndirectCommand={?=Q{GTRange=QQ}{GTData=^vQ}}{GTMTLIndirectCommandEncoder=^{GTMTLIndirectCommandBufferDescriptor}QQQQQQQQQQQQQQQQQQQQQQQQQQ}{GTMTLIndirectResources=^{apr_array_header_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}^{apr_hash_t}C[7c]}*}16q24^{apr_hash_t=}32"
```
