## JavaScriptCore

> `/System/iOSSupport/System/Library/Frameworks/JavaScriptCore.framework/Versions/A/JavaScriptCore`

```diff

-626.1.17.11.6
-  __TEXT.__text: 0x1e1fd10
+626.2.3.11.1
+  __TEXT.__text: 0x1e1fed0
   __TEXT.__jsc_int: 0x68cf8
   __TEXT.__objc_methlist: 0xb9c
   __TEXT.__const: 0xa5664
   __TEXT.__dlsym_cstr: 0x34
-  __TEXT.__cstring: 0x10ec74
+  __TEXT.__cstring: 0x10bb5d
   __TEXT.__oslogstring: 0xafc
   __TEXT.__gcc_except_tab: 0x2ab0
   __TEXT.__ustring: 0x10
-  __TEXT.__unwind_info: 0x1e870
+  __TEXT.__unwind_info: 0x1e878
   __TEXT.__eh_frame: 0x280
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libicucore.A.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 39098
-  Symbols:   49158
+  Functions: 39099
+  Symbols:   49159
   CStrings:  24975
 
Symbols:
+ __ZN3JSC14JSModuleRecord19getOrMakeExecutableEPNS_14JSGlobalObjectE
+ __ZN3WTF22setSDKAlignedBehaviorsENS_6BitSetILm115EjEE
- __ZN3WTF22setSDKAlignedBehaviorsENS_6BitSetILm114EjEE
Functions:
~ __ZN3WTF19sdkAlignedBehaviorsEv : 1276 -> 1304
~ _pas_mar_get_allocation_record : 404 -> 396
~ __ZN3JSC23JSGenericTypedArrayViewINS_12Int16AdaptorEE24copyFromDoubleShapeArrayEmPNS_7JSArrayEmm : 204 -> 200
~ __ZN3JSC2B33Air6Greedy15GreedyAllocator17allocateRegistersILNS0_4BankE0EEEvv : 28816 -> 28912
~ __ZN3JSC2B33Air6Greedy15GreedyAllocator17allocateRegistersILNS0_4BankE1EEEvv : 31592 -> 31624
~ __ZN3JSC3DFG5parseERNS0_5GraphE : 9832 -> 9852
~ __ZN3WTF11PrintStream10atomicallyIZN3JSC3DFG8CFAPhase15performBlockCFAEPNS3_10BasicBlockEEUlRT_E_EEvRKS7_ : 4116 -> 4160
~ __ZN3JSC3DFG13safeToExecuteINS0_19AtTailAbstractStateEEEbRT_RNS0_5GraphEPNS0_4NodeEb : 2520 -> 2564
~ __ZN3WTF7dataLogIJA2_cNS_12ASCIILiteralES1_EEEvDpRKT_ : 280 -> 284
~ __ZN3JSC18CyclicModuleRecord21initializeEnvironmentEPNS_14JSGlobalObjectEN3WTF6RefPtrINS_13ScriptFetcherENS3_12RawPtrTraitsIS5_EENS3_21DefaultRefDerefTraitsIS5_EEEE : 6144 -> 5980
~ __ZN3JSCL41intlSegmenterPrototypeFuncResolvedOptionsEPNS_14JSGlobalObjectEPNS_9CallFrameE : 856 -> 844
+ __ZN3JSC14JSModuleRecord19getOrMakeExecutableEPNS_14JSGlobalObjectE
~ __ZN3JSC4Wasm16InliningDecision6expandEv : 1688 -> 1708
~ __ZZN3WTF12ScopedLambdaIFvRN3JSC2B33Air4InstEEEC1IRZNS1_4Wasm7OMGPlan15dumpDisassemblyERKNS9_6CalleeERNS9_18CompilationContextERNS1_10LinkBufferERKNS9_3RTTENS9_18FunctionSpaceIndexEE3$_0EEOT_ENUlPvS5_E_8__invokeESQ_S5_ : 1928 -> 1924
~ __ZN3WTF13PriorityQueueIN3JSC4Wasm8Worklist12QueueElementENS3_27QueueElementIsLowerPriorityELm10EE7dequeueEv : 832 -> 888
~ __ZN3JSCL26tryAllocateResizableMemoryEPNS_2VMEmm : 1016 -> 1024
~ __ZN3JSC4Wasm4PlanD0Ev : 68 -> 132
CStrings:
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/Assertions.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/Box.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/CheckedArithmetic.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/CheckedPtr.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/CheckedRef.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/ConcurrentPtrHashSet.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/Deque.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/Dominators.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/FastBitVector.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/HashTable.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/IndexMap.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/InlineMap.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/IntervalSet.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/LEBDecoder.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/LazyRef.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/LazyUniqueRef.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/LockAlgorithmInlines.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/Markable.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/NaturalLoops.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/RedBlackTree.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/RefCounted.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/RefPtr.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/RobinHoodHashTable.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/SequesteredAllocator.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/SequesteredImmortalHeap.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/SinglyLinkedListWithTail.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/StdLibExtras.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/ThreadSafeWeakHashSet.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/ThreadSafeWeakPtr.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/TypeCasts.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/Vector.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/WeakPtr.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/WeakRef.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/text/StringBuilder.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/text/StringCommon.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/text/StringConcatenate.h"
+ "/^sdk/System/iOSSupport/usr/local/include/wtf/text/StringImpl.h"
+ "CallOptimizationResult JSC::DFG::ByteCodeParser::handleIntrinsicCall(Node *, Operand, CallVariant, Intrinsic, int, int, BytecodeIndex, NodeType, InlineCallFrame::Kind, CodeSpecializationKind, SpeculatedType, const ChecksFunctor &) [ChecksFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:2348:39)]"
+ "LValue JSC::FTL::(anonymous namespace)::LowerDFGToB3::emitCodeBasedOnEndiannessBranch(LValue, const F1 &, const F2 &) [F1 = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22098:45), F2 = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22104:42)]"
+ "LValue JSC::FTL::(anonymous namespace)::LowerDFGToB3::emitCodeBasedOnEndiannessBranch(LValue, const F1 &, const F2 &) [F1 = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22135:49), F2 = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22138:46)]"
+ "LValue JSC::FTL::(anonymous namespace)::LowerDFGToB3::emitCodeBasedOnEndiannessBranch(LValue, const F1 &, const F2 &) [F1 = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22158:49), F2 = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22161:46)]"
+ "LValue JSC::FTL::(anonymous namespace)::LowerDFGToB3::emitCodeBasedOnEndiannessBranch(LValue, const F1 &, const F2 &) [F1 = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22177:45), F2 = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22181:42)]"
+ "LValue JSC::FTL::(anonymous namespace)::LowerDFGToB3::emitCodeBasedOnEndiannessBranch(LValue, const F1 &, const F2 &) [F1 = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22206:45), F2 = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22210:42)]"
+ "LValue JSC::FTL::(anonymous namespace)::LowerDFGToB3::emitCodeBasedOnEndiannessBranch(LValue, const F1 &, const F2 &) [F1 = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22235:45), F2 = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22239:42)]"
+ "auto JSC::DFG::ByteCodeParser::handleIntrinsicCall(Node *, Operand, CallVariant, Intrinsic, int, int, BytecodeIndex, NodeType, InlineCallFrame::Kind, CodeSpecializationKind, SpeculatedType, const (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:2348:39) &)::(anonymous class)::operator()() const"
+ "auto JSC::DFG::ByteCodeParser::handleIntrinsicCall(Node *, Operand, CallVariant, Intrinsic, int, int, BytecodeIndex, NodeType, InlineCallFrame::Kind, CodeSpecializationKind, SpeculatedType, const (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:2348:39) &)::(anonymous class)::operator()(Node *) const"
+ "auto JSC::FTL::(anonymous namespace)::LowerDFGToB3::compileCallOrConstructVarargsSpread()::(anonymous class)::operator()(auto, Node *) const [self:auto = std::reference_wrapper<const WTF::RecursableLambda<(lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:14486:70)>>]"
+ "auto JSC::FTL::(anonymous namespace)::LowerDFGToB3::compileForwardVarargsWithSpread()::(anonymous class)::operator()(auto, Node *, LValue) const [self:auto = std::reference_wrapper<const WTF::RecursableLambda<(lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:15527:47)>>]"
+ "bool JSC::DFG::ByteCodeParser::handleIntrinsicGetter(Operand, SpeculatedType, const GetByVariant &, Node *, Node *, const ChecksFunctor &) [ChecksFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:7495:32)]"
+ "bool JSC::DFG::ByteCodeParser::handleRecursiveTailCall(Node *, CallVariant, int, int, const ChecksFunctor &) [ChecksFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:2348:39)]"
+ "void JSC::DFG::ByteCodeParser::inlineCall(Node *, Operand, CallVariant, int, int, InlineCallFrame::Kind, BasicBlock *, const ChecksFunctor &) [ChecksFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:2432:24)]"
+ "void JSC::DFG::ByteCodeParser::inlineCall(Node *, Operand, CallVariant, int, int, InlineCallFrame::Kind, BasicBlock *, const ChecksFunctor &) [ChecksFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:2503:25)]"
+ "void JSC::DFG::clobberize(Graph &, Node *, const ReadFunctor &, const WriteFunctor &, const DefFunctor &, const ClobberTopFunctor &) [ReadFunctor = JSC::DFG::NoOpClobberize, WriteFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/dfg/DFGArgumentsEliminationPhase.cpp:617:21), DefFunctor = JSC::DFG::NoOpClobberize, ClobberTopFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/dfg/DFGClobberize.h:53:47)]"
+ "void JSC::DFG::clobberize(Graph &, Node *, const ReadFunctor &, const WriteFunctor &, const DefFunctor &, const ClobberTopFunctor &) [ReadFunctor = JSC::DFG::NoOpClobberize, WriteFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/dfg/DFGArgumentsEliminationPhase.cpp:784:25), DefFunctor = JSC::DFG::NoOpClobberize, ClobberTopFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/dfg/DFGClobberize.h:53:47)]"
+ "void JSC::DFG::clobberize(Graph &, Node *, const ReadFunctor &, const WriteFunctor &, const DefFunctor &, const ClobberTopFunctor &) [ReadFunctor = JSC::DFG::NoOpClobberize, WriteFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/dfg/DFGClobbersExitState.cpp:126:13), DefFunctor = JSC::DFG::NoOpClobberize, ClobberTopFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/dfg/DFGClobberize.h:53:47)]"
+ "void JSC::FTL::(anonymous namespace)::LowerDFGToB3::compare(const IntFunctor &, const DoubleFunctor &, C_JITOperation_TT, C_JITOperation_B_GJssJss, S_JITOperation_GJJ) [IntFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13904:13), DoubleFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13907:13)]"
+ "void JSC::FTL::(anonymous namespace)::LowerDFGToB3::compare(const IntFunctor &, const DoubleFunctor &, C_JITOperation_TT, C_JITOperation_B_GJssJss, S_JITOperation_GJJ) [IntFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13918:13), DoubleFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13921:13)]"
+ "void JSC::FTL::(anonymous namespace)::LowerDFGToB3::compare(const IntFunctor &, const DoubleFunctor &, C_JITOperation_TT, C_JITOperation_B_GJssJss, S_JITOperation_GJJ) [IntFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13932:13), DoubleFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13935:13)]"
+ "void JSC::FTL::(anonymous namespace)::LowerDFGToB3::compare(const IntFunctor &, const DoubleFunctor &, C_JITOperation_TT, C_JITOperation_B_GJssJss, S_JITOperation_GJJ) [IntFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13946:13), DoubleFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13949:13)]"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/Assertions.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/Box.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/CheckedArithmetic.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/CheckedPtr.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/CheckedRef.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/ConcurrentPtrHashSet.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/Deque.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/Dominators.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/FastBitVector.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/HashTable.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/IndexMap.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/InlineMap.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/IntervalSet.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/LEBDecoder.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/LazyRef.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/LazyUniqueRef.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/LockAlgorithmInlines.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/Markable.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/NaturalLoops.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/RedBlackTree.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/RefCounted.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/RefPtr.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/RobinHoodHashTable.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/SequesteredAllocator.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/SequesteredImmortalHeap.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/SinglyLinkedListWithTail.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/StdLibExtras.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/ThreadSafeWeakHashSet.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/ThreadSafeWeakPtr.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/TypeCasts.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/Vector.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/WeakPtr.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/WeakRef.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/text/StringBuilder.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/text/StringCommon.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/text/StringConcatenate.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX27.3.Internal.sdk/System/iOSSupport/usr/local/include/wtf/text/StringImpl.h"
- "CallOptimizationResult JSC::DFG::ByteCodeParser::handleIntrinsicCall(Node *, Operand, CallVariant, Intrinsic, int, int, BytecodeIndex, NodeType, InlineCallFrame::Kind, CodeSpecializationKind, SpeculatedType, const ChecksFunctor &) [ChecksFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:2344:39)]"
- "LValue JSC::FTL::(anonymous namespace)::LowerDFGToB3::emitCodeBasedOnEndiannessBranch(LValue, const F1 &, const F2 &) [F1 = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22086:45), F2 = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22092:42)]"
- "LValue JSC::FTL::(anonymous namespace)::LowerDFGToB3::emitCodeBasedOnEndiannessBranch(LValue, const F1 &, const F2 &) [F1 = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22123:49), F2 = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22126:46)]"
- "LValue JSC::FTL::(anonymous namespace)::LowerDFGToB3::emitCodeBasedOnEndiannessBranch(LValue, const F1 &, const F2 &) [F1 = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22146:49), F2 = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22149:46)]"
- "LValue JSC::FTL::(anonymous namespace)::LowerDFGToB3::emitCodeBasedOnEndiannessBranch(LValue, const F1 &, const F2 &) [F1 = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22165:45), F2 = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22169:42)]"
- "LValue JSC::FTL::(anonymous namespace)::LowerDFGToB3::emitCodeBasedOnEndiannessBranch(LValue, const F1 &, const F2 &) [F1 = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22194:45), F2 = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22198:42)]"
- "LValue JSC::FTL::(anonymous namespace)::LowerDFGToB3::emitCodeBasedOnEndiannessBranch(LValue, const F1 &, const F2 &) [F1 = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22223:45), F2 = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:22227:42)]"
- "auto JSC::DFG::ByteCodeParser::handleIntrinsicCall(Node *, Operand, CallVariant, Intrinsic, int, int, BytecodeIndex, NodeType, InlineCallFrame::Kind, CodeSpecializationKind, SpeculatedType, const (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:2344:39) &)::(anonymous class)::operator()() const"
- "auto JSC::DFG::ByteCodeParser::handleIntrinsicCall(Node *, Operand, CallVariant, Intrinsic, int, int, BytecodeIndex, NodeType, InlineCallFrame::Kind, CodeSpecializationKind, SpeculatedType, const (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:2344:39) &)::(anonymous class)::operator()(Node *) const"
- "auto JSC::FTL::(anonymous namespace)::LowerDFGToB3::compileCallOrConstructVarargsSpread()::(anonymous class)::operator()(auto, Node *) const [self:auto = std::reference_wrapper<const WTF::RecursableLambda<(lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:14474:70)>>]"
- "auto JSC::FTL::(anonymous namespace)::LowerDFGToB3::compileForwardVarargsWithSpread()::(anonymous class)::operator()(auto, Node *, LValue) const [self:auto = std::reference_wrapper<const WTF::RecursableLambda<(lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:15515:47)>>]"
- "bool JSC::DFG::ByteCodeParser::handleIntrinsicGetter(Operand, SpeculatedType, const GetByVariant &, Node *, Node *, const ChecksFunctor &) [ChecksFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:7416:32)]"
- "bool JSC::DFG::ByteCodeParser::handleRecursiveTailCall(Node *, CallVariant, int, int, const ChecksFunctor &) [ChecksFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:2344:39)]"
- "void JSC::DFG::ByteCodeParser::inlineCall(Node *, Operand, CallVariant, int, int, InlineCallFrame::Kind, BasicBlock *, const ChecksFunctor &) [ChecksFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:2428:24)]"
- "void JSC::DFG::ByteCodeParser::inlineCall(Node *, Operand, CallVariant, int, int, InlineCallFrame::Kind, BasicBlock *, const ChecksFunctor &) [ChecksFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/dfg/DFGByteCodeParser.cpp:2499:25)]"
- "void JSC::DFG::clobberize(Graph &, Node *, const ReadFunctor &, const WriteFunctor &, const DefFunctor &, const ClobberTopFunctor &) [ReadFunctor = JSC::DFG::NoOpClobberize, WriteFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/dfg/DFGArgumentsEliminationPhase.cpp:556:21), DefFunctor = JSC::DFG::NoOpClobberize, ClobberTopFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/dfg/DFGClobberize.h:53:47)]"
- "void JSC::DFG::clobberize(Graph &, Node *, const ReadFunctor &, const WriteFunctor &, const DefFunctor &, const ClobberTopFunctor &) [ReadFunctor = JSC::DFG::NoOpClobberize, WriteFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/dfg/DFGArgumentsEliminationPhase.cpp:723:25), DefFunctor = JSC::DFG::NoOpClobberize, ClobberTopFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/dfg/DFGClobberize.h:53:47)]"
- "void JSC::DFG::clobberize(Graph &, Node *, const ReadFunctor &, const WriteFunctor &, const DefFunctor &, const ClobberTopFunctor &) [ReadFunctor = JSC::DFG::NoOpClobberize, WriteFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/dfg/DFGClobbersExitState.cpp:118:13), DefFunctor = JSC::DFG::NoOpClobberize, ClobberTopFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/dfg/DFGClobberize.h:53:47)]"
- "void JSC::FTL::(anonymous namespace)::LowerDFGToB3::compare(const IntFunctor &, const DoubleFunctor &, C_JITOperation_TT, C_JITOperation_B_GJssJss, S_JITOperation_GJJ) [IntFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13892:13), DoubleFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13895:13)]"
- "void JSC::FTL::(anonymous namespace)::LowerDFGToB3::compare(const IntFunctor &, const DoubleFunctor &, C_JITOperation_TT, C_JITOperation_B_GJssJss, S_JITOperation_GJJ) [IntFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13906:13), DoubleFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13909:13)]"
- "void JSC::FTL::(anonymous namespace)::LowerDFGToB3::compare(const IntFunctor &, const DoubleFunctor &, C_JITOperation_TT, C_JITOperation_B_GJssJss, S_JITOperation_GJJ) [IntFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13920:13), DoubleFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13923:13)]"
- "void JSC::FTL::(anonymous namespace)::LowerDFGToB3::compare(const IntFunctor &, const DoubleFunctor &, C_JITOperation_TT, C_JITOperation_B_GJssJss, S_JITOperation_GJJ) [IntFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13934:13), DoubleFunctor = (lambda at /AppleInternal/Library/BuildRoots/<BUILDROOT>/Library/Caches/com.apple.xbs/TemporaryDirectory.<TMP>/Sources/JavaScriptCore_iosmac/Source/JavaScriptCore/ftl/FTLLowerDFGToB3.cpp:13937:13)]"
```
