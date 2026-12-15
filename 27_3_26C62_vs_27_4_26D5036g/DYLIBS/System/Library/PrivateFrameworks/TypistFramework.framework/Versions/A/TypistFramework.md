## TypistFramework

> `/System/Library/PrivateFrameworks/TypistFramework.framework/Versions/A/TypistFramework`

```diff

-508.1.0.0.0
-  __TEXT.__text: 0x1a14c
-  __TEXT.__objc_methlist: 0x19fc
-  __TEXT.__const: 0x3f2
-  __TEXT.__ustring: 0xb72
-  __TEXT.__cstring: 0x3082
-  __TEXT.__gcc_except_tab: 0x1fc
+509.2.0.0.0
+  __TEXT.__text: 0x1e0e0
+  __TEXT.__objc_methlist: 0x214c
+  __TEXT.__const: 0x432
+  __TEXT.__ustring: 0xb0c
+  __TEXT.__cstring: 0x3272
+  __TEXT.__gcc_except_tab: 0x650
   __TEXT.__oslogstring: 0xc
   __TEXT.__swift5_typeref: 0xaa
   __TEXT.__constg_swiftt: 0xb0

   __TEXT.__swift5_fieldmd: 0x94
   __TEXT.__swift5_proto: 0x4
   __TEXT.__swift5_types: 0x10
-  __TEXT.__unwind_info: 0x798
+  __TEXT.__unwind_info: 0x9f8
   __TEXT.__eh_frame: 0x48
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x130
-  __DATA_CONST.__objc_classlist: 0xd0
+  __DATA_CONST.__const: 0x720
+  __DATA_CONST.__objc_classlist: 0x118
   __DATA_CONST.__objc_catlist: 0x28
-  __DATA_CONST.__objc_protolist: 0x20
+  __DATA_CONST.__objc_protolist: 0x30
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1340
-  __DATA_CONST.__objc_superrefs: 0x68
-  __DATA_CONST.__objc_arraydata: 0x2008
-  __DATA_CONST.__got: 0x220
-  __AUTH_CONST.__const: 0xa38
-  __AUTH_CONST.__cfstring: 0xa4e0
-  __AUTH_CONST.__objc_const: 0x2840
-  __AUTH_CONST.__objc_intobj: 0x1320
-  __AUTH_CONST.__objc_arrayobj: 0x60
-  __AUTH_CONST.__objc_dictobj: 0x78
+  __DATA_CONST.__objc_selrefs: 0x1848
+  __DATA_CONST.__objc_superrefs: 0xa0
+  __DATA_CONST.__objc_arraydata: 0x1eb0
+  __DATA_CONST.__got: 0x2b0
+  __AUTH_CONST.__const: 0xaf8
+  __AUTH_CONST.__cfstring: 0xa480
+  __AUTH_CONST.__objc_const: 0x3828
+  __AUTH_CONST.__objc_intobj: 0x14b8
+  __AUTH_CONST.__objc_arrayobj: 0x90
+  __AUTH_CONST.__objc_dictobj: 0xa0
   __AUTH_CONST.__objc_doubleobj: 0x70
-  __AUTH_CONST.__auth_got: 0x4b0
-  __AUTH.__objc_data: 0x688
+  __AUTH_CONST.__auth_got: 0x518
+  __AUTH.__objc_data: 0x958
   __AUTH.__data: 0x28
-  __DATA.__objc_ivar: 0x180
-  __DATA.__data: 0x1e0
-  __DATA.__bss: 0x2b0
+  __DATA.__objc_ivar: 0x204
+  __DATA.__data: 0x2a0
+  __DATA.__bss: 0x330
   __DATA_DIRTY.__objc_data: 0x1b8
-  __DATA_DIRTY.__bss: 0x58
+  __DATA_DIRTY.__bss: 0x18
   - /System/Library/Frameworks/Carbon.framework/Versions/A/Carbon
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreGraphics.framework/Versions/A/CoreGraphics

   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /System/Library/Frameworks/NaturalLanguage.framework/Versions/A/NaturalLanguage
   - /System/Library/Frameworks/QuartzCore.framework/Versions/A/QuartzCore
+  - /System/Library/Frameworks/Security.framework/Versions/A/Security
   - /System/Library/PrivateFrameworks/AssistantServices.framework/Versions/A/AssistantServices
   - /System/Library/PrivateFrameworks/BaseBoard.framework/Versions/A/BaseBoard
   - /System/Library/PrivateFrameworks/FrontBoardServices.framework/Versions/A/FrontBoardServices
   - /System/Library/PrivateFrameworks/GraphicsServices.framework/Versions/A/GraphicsServices
+  - /System/Library/PrivateFrameworks/HID.framework/Versions/A/HID
   - /System/Library/PrivateFrameworks/MathTypesetting.framework/Versions/A/MathTypesetting
   - /System/Library/PrivateFrameworks/Recap.framework/Versions/A/Recap
+  - /System/Library/PrivateFrameworks/TextInput.framework/Versions/A/TextInput
   - /usr/lib/libAccessibility.dylib
   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 675
-  Symbols:   1609
-  CStrings:  1349
+  Functions: 845
+  Symbols:   2109
+  CStrings:  1354
 
Symbols:
+ +[TYHardwareKeyboardAttachment servicePropertiesForDescription:]
+ +[TYHardwareKeyboardDescription defaultPhysicalTypeForRegion:]
+ +[TYHardwareKeyboardDescription descriptionForCurrentInputMode]
+ +[TYHardwareKeyboardDescription descriptionForLegacyLanguage:]
+ +[TYHardwareKeyboardDescription descriptionWithInputModeIdentifier:]
+ +[TYHardwareKeyboardDescription descriptionWithRegion:]
+ +[TYHardwareKeyboardDescription descriptionWithRegion:layout:]
+ +[TYHardwareKeyboardDescription descriptionWithRegion:physicalType:layout:]
+ +[TYHardwareKeyboardDescription descriptionWithRegionName:]
+ +[TYHardwareKeyboardDescription knownRegions]
+ +[TYHardwareKeyboardDescription legacyLanguageForCountryCode:]
+ +[TYHardwareKeyboardDescription legacyLanguageToLayoutName]
+ +[TYHardwareKeyboardDescription legacyLayoutNameToLanguage]
+ +[TYKeyTranslator collectSequencesForLayout:physicalType:into:error:]
+ +[TYKeyTranslator layoutIndependentKeys]
+ +[TYKeyTranslator macKeyboardTypeForPhysicalType:]
+ +[TYKeyTranslator modifierKeys]
+ +[TYKeyTranslator translatorForLayout:physicalType:error:]
+ +[TYKeyTranslator virtualKeyCodesForKeyboardType:]
+ +[TYKeyboardLayoutChange activeInputModeIdentifier]
+ +[TYKeyboardLayoutChange applyLayout:error:]
+ +[TYKeyboardLayoutChange checkLayout:error:]
+ +[TYKeyboardLayoutChange layoutInEffectForRegion:]
+ +[TYKeyboardLayoutChange restoreStrandedChanges]
+ +[TYKeyboardLayoutChange selectInputSource:]
+ +[TYVirtualKeyboardService anyKeyboardAttached]
+ +[TYVirtualKeyboardService eventSystemKeyboards]
+ +[TYVirtualKeyboardService foreignEventSystemKeyboards]
+ +[TYVirtualKeyboardService processCanPublishServices]
+ +[TYVirtualKeyboardService publishedIdentifiers]
+ +[TypistDevanagariSyllable conjunctLigatureAtIndex:inGrapheme:]
+ +[TypistDevanagariSyllable conjunctLigatureTypeForFirstConsonant:secondConsonant:]
+ +[TypistDevanagariSyllable frameConsonantKeyForConjunctLigature:]
+ +[TypistDevanagariSyllable isLongIIMatra:]
+ +[TypistHWKeyboard anyHardwareKeyboardAttached]
+ +[TypistKeyboardDataInputUIClient canReportDrawingOfVisibleKeyplane]
+ +[TypistKeyboardDataInputUIClient getDrawingOfVisibleKeyplane]
+ +[TypistKeyboardUtilities textFromReader:matching:pollInterval:timeout:matched:]
+ +[TypistKeyboardUtilities(MathUtilities) actAimForKey:]
+ +[TypistKeyboardUtilities(MathUtilities) actKeyStringForKey:]
+ +[TypistKeyboardUtilities(MathUtilities) applyACTErrorFromGenerator:toPoint:key:rect:keyboardToScreen:]
+ +[TypistKeyboardUtilities(MathUtilities) applyACTErrorFromGenerator:toPoint:key:rect:scale:keyboardToScreen:]
+ +[TypistKeyboardUtilities(MathUtilities) generateGaussianPointWithMean:andSigma:carry:]
+ +[TypistKeyboardUtilities(MathUtilities) generateThumbArcPointForKeyCenter:reference:errorScale:overextensionRate:crampingRate:millimetresPerPoint:carry:]
+ +[TypistKeyboardUtilities(MathUtilities) generateThumbReachPointForKeyCenter:reference:errorScale:millimetresPerPoint:carry:]
+ +[TypistKeyboardUtilities(MathUtilities) generateTwoThumbArcPointForKeyCenter:leftReference:rightReference:errorScale:overextensionRate:crampingRate:millimetresPerPoint:carry:]
+ +[TypistKeyboardUtilities(MathUtilities) generateUniformPointWithMean:andBounds:carry:]
+ +[TypistKeyboardUtilities(MathUtilities) keyPitchOfPoints:]
+ +[TypistKeyboardUtilities(MathUtilities) paddedFrameForKey:]
+ +[TypistKeyboardUtilities(MathUtilities) validatedMT19937Seed:]
+ -[TYHardwareKeyboardAttachment .cxx_destruct]
+ -[TYHardwareKeyboardAttachment attach:]
+ -[TYHardwareKeyboardAttachment dealloc]
+ -[TYHardwareKeyboardAttachment deliver:completion:]
+ -[TYHardwareKeyboardAttachment deliveries]
+ -[TYHardwareKeyboardAttachment deliveryQueue]
+ -[TYHardwareKeyboardAttachment detach:]
+ -[TYHardwareKeyboardAttachment initWithDescription:]
+ -[TYHardwareKeyboardAttachment keyboardDescription]
+ -[TYHardwareKeyboardAttachment layoutChange]
+ -[TYHardwareKeyboardAttachment service]
+ -[TYHardwareKeyboardAttachment setLayoutChange:]
+ -[TYHardwareKeyboardAttachment waitForDeliveries]
+ -[TYHardwareKeyboardDescription .cxx_destruct]
+ -[TYHardwareKeyboardDescription copyWithZone:]
+ -[TYHardwareKeyboardDescription countryCode]
+ -[TYHardwareKeyboardDescription description]
+ -[TYHardwareKeyboardDescription hash]
+ -[TYHardwareKeyboardDescription initWithRegion:physicalType:layout:]
+ -[TYHardwareKeyboardDescription isEqual:]
+ -[TYHardwareKeyboardDescription keyboardLanguage]
+ -[TYHardwareKeyboardDescription layout]
+ -[TYHardwareKeyboardDescription legacyLanguage]
+ -[TYHardwareKeyboardDescription legacyLayoutName]
+ -[TYHardwareKeyboardDescription physicalType]
+ -[TYHardwareKeyboardDescription region]
+ -[TYHardwareKeyboardDescription setLayout:]
+ -[TYHardwareKeyboardDescription setPhysicalType:]
+ -[TYHardwareKeyboardDescription setRegion:]
+ -[TYKeyTranslator .cxx_destruct]
+ -[TYKeyTranslator deadKeySequenceForCharacter:]
+ -[TYKeyTranslator deadKeySequences]
+ -[TYKeyTranslator initWithLayout:physicalType:learned:]
+ -[TYKeyTranslator layout]
+ -[TYKeyTranslator sequenceForCharacter:]
+ -[TYKeyTranslator sequences]
+ -[TYKeyTranslator setDeadKeySequences:]
+ -[TYKeyTranslator setLayout:]
+ -[TYKeyTranslator setSequences:]
+ -[TYKeyboardLayoutChange .cxx_destruct]
+ -[TYKeyboardLayoutChange applied]
+ -[TYKeyboardLayoutChange enabledSource]
+ -[TYKeyboardLayoutChange init]
+ -[TYKeyboardLayoutChange isStillInEffect]
+ -[TYKeyboardLayoutChange original]
+ -[TYKeyboardLayoutChange ownerBootSession]
+ -[TYKeyboardLayoutChange ownerPID]
+ -[TYKeyboardLayoutChange ownerStartTime]
+ -[TYKeyboardLayoutChange restore:]
+ -[TYKeyboardLayoutChange restored]
+ -[TYKeyboardLayoutChange setApplied:]
+ -[TYKeyboardLayoutChange setEnabledSource:]
+ -[TYKeyboardLayoutChange setOriginal:]
+ -[TYKeyboardLayoutChange setOwnerBootSession:]
+ -[TYKeyboardLayoutChange setOwnerPID:]
+ -[TYKeyboardLayoutChange setOwnerStartTime:]
+ -[TYKeyboardLayoutChange setRestored:]
+ -[TYKeystroke .cxx_destruct]
+ -[TYKeystroke advance]
+ -[TYKeystroke down]
+ -[TYKeystroke key]
+ -[TYKeystroke setAdvance:]
+ -[TYKeystroke setDown:]
+ -[TYKeystroke setKey:]
+ -[TYKeystrokePlan .cxx_destruct]
+ -[TYKeystrokePlan chordDescription]
+ -[TYKeystrokePlan chords]
+ -[TYKeystrokePlan init]
+ -[TYKeystrokePlan key:down:advance:]
+ -[TYKeystrokePlan keystrokes]
+ -[TYKeystrokePlan setChords:]
+ -[TYKeystrokePlan setKeystrokes:]
+ -[TYKeystrokePlan setUntypeable:]
+ -[TYKeystrokePlan untypeable]
+ -[TYKeystrokePlan wait:]
+ -[TYSequenceCollector .cxx_destruct]
+ -[TYSequenceCollector costs]
+ -[TYSequenceCollector deadKeys]
+ -[TYSequenceCollector init]
+ -[TYSequenceCollector offer:forText:]
+ -[TYSequenceCollector offerDeadKey:forText:]
+ -[TYSequenceCollector order]
+ -[TYSequenceCollector sequences]
+ -[TYSequenceCollector setCosts:]
+ -[TYSequenceCollector setDeadKeys:]
+ -[TYSequenceCollector setOrder:]
+ -[TYSequenceCollector setSequences:]
+ -[TYUsagePair hash]
+ -[TYUsagePair isEqual:]
+ -[TYVirtualKeyboardService .cxx_destruct]
+ -[TYVirtualKeyboardService attachWithTimeout:error:]
+ -[TYVirtualKeyboardService cancelled]
+ -[TYVirtualKeyboardService copyEventMatching:forService:]
+ -[TYVirtualKeyboardService dealloc]
+ -[TYVirtualKeyboardService detachWithTimeout:error:]
+ -[TYVirtualKeyboardService dispatchKeyWithUsagePage:usage:down:]
+ -[TYVirtualKeyboardService dynamicProperties]
+ -[TYVirtualKeyboardService initWithProperties:]
+ -[TYVirtualKeyboardService isAttached]
+ -[TYVirtualKeyboardService notification:withProperty:forService:]
+ -[TYVirtualKeyboardService openedSemaphore]
+ -[TYVirtualKeyboardService opened]
+ -[TYVirtualKeyboardService properties]
+ -[TYVirtualKeyboardService propertyForKey:forService:]
+ -[TYVirtualKeyboardService serviceID]
+ -[TYVirtualKeyboardService serviceQueue]
+ -[TYVirtualKeyboardService service]
+ -[TYVirtualKeyboardService setCancelled:]
+ -[TYVirtualKeyboardService setDynamicProperties:]
+ -[TYVirtualKeyboardService setOpened:]
+ -[TYVirtualKeyboardService setOpenedSemaphore:]
+ -[TYVirtualKeyboardService setOutputEvent:forService:]
+ -[TYVirtualKeyboardService setProperty:forKey:forService:]
+ -[TYVirtualKeyboardService setService:]
+ -[TYVirtualKeyboardService setServiceID:]
+ -[TYVirtualKeyboardService setServiceQueue:]
+ -[TYVirtualKeyboardService tearDown]
+ -[TypistDrawnKey .cxx_destruct]
+ -[TypistDrawnKey displayString]
+ -[TypistDrawnKey drawnStrings]
+ -[TypistDrawnKey isDualString]
+ -[TypistDrawnKey name]
+ -[TypistDrawnKey secondaryDisplayStrings]
+ -[TypistDrawnKey setDisplayString:]
+ -[TypistDrawnKey setDrawnStrings:]
+ -[TypistDrawnKey setIsDualString:]
+ -[TypistDrawnKey setName:]
+ -[TypistDrawnKey setSecondaryDisplayStrings:]
+ -[TypistHWKeyboard attach:]
+ -[TypistHWKeyboard attachLegacy:]
+ -[TypistHWKeyboard attachment]
+ -[TypistHWKeyboard currentAttachment]
+ -[TypistHWKeyboard detach:]
+ -[TypistHWKeyboard initWithDescription:]
+ -[TypistHWKeyboard isAttached]
+ -[TypistHWKeyboard joinLegacyAttachment]
+ -[TypistHWKeyboard keyboardDescription]
+ -[TypistHWKeyboard legacy]
+ -[TypistHWKeyboard notAttachedError]
+ -[TypistHWKeyboard planForText:translator:]
+ -[TypistHWKeyboard playKeystrokesAndWait:]
+ -[TypistHWKeyboard setAttachment:]
+ -[TypistHWKeyboard setCurrentAttachment:]
+ -[TypistHWKeyboard setKeyboardDescription:]
+ -[TypistHWKeyboard setLegacy:]
+ -[TypistHWKeyboard translator:]
+ -[TypistHWKeyboard typeString:error:]
+ -[TypistHWKeyboard usagePairsForPlan:]
+ -[TypistKeyboard attachHardwareKeyboardWithDescription:error:]
+ -[TypistKeyboard initWithHardwareKeyboardDescription:error:]
+ -[TypistKeyplaneDrawing .cxx_destruct]
+ -[TypistKeyplaneDrawing asPropertyList]
+ -[TypistKeyplaneDrawing isAutoShifted]
+ -[TypistKeyplaneDrawing isShiftLocked]
+ -[TypistKeyplaneDrawing isShifted]
+ -[TypistKeyplaneDrawing keyplaneName]
+ -[TypistKeyplaneDrawing keys]
+ -[TypistKeyplaneDrawing setIsAutoShifted:]
+ -[TypistKeyplaneDrawing setIsShiftLocked:]
+ -[TypistKeyplaneDrawing setIsShifted:]
+ -[TypistKeyplaneDrawing setKeyplaneName:]
+ -[TypistKeyplaneDrawing setKeys:]
+ GCC_except_table13
+ GCC_except_table15
+ GCC_except_table16
+ GCC_except_table17
+ GCC_except_table18
+ GCC_except_table2
+ GCC_except_table20
+ GCC_except_table21
+ GCC_except_table23
+ GCC_except_table26
+ GCC_except_table29
+ GCC_except_table37
+ GCC_except_table38
+ GCC_except_table39
+ GCC_except_table40
+ GCC_except_table42
+ GCC_except_table43
+ GCC_except_table5
+ GCC_except_table63
+ GCC_except_table7
+ _CFBooleanGetTypeID
+ _CFBooleanGetValue
+ _CFGetTypeID
+ _CFPreferencesAppSynchronize
+ _CFPreferencesCopyAppValue
+ _CFPreferencesSetAppValue
+ _CFRetain
+ _CGAffineTransformInvert
+ _CGRectApplyAffineTransform
+ _IOHIDEventCreateKeyboardEvent
+ _IOHIDEventSetIntegerValue
+ _NSLocalizedDescriptionKey
+ _OBJC_CLASS_$_HIDVirtualEventService
+ _OBJC_CLASS_$_NSDistributedNotificationCenter
+ _OBJC_CLASS_$_NSError
+ _OBJC_CLASS_$_NSHashTable
+ _OBJC_CLASS_$_NSMutableSet
+ _OBJC_CLASS_$_NSPredicate
+ _OBJC_CLASS_$_NSUUID
+ _OBJC_CLASS_$_TYHardwareKeyboardAttachment
+ _OBJC_CLASS_$_TYHardwareKeyboardDescription
+ _OBJC_CLASS_$_TYKeyTranslator
+ _OBJC_CLASS_$_TYKeyboardLayoutChange
+ _OBJC_CLASS_$_TYKeystroke
+ _OBJC_CLASS_$_TYKeystrokePlan
+ _OBJC_CLASS_$_TYSequenceCollector
+ _OBJC_CLASS_$_TYVirtualKeyboardService
+ _OBJC_CLASS_$_TypistDrawnKey
+ _OBJC_CLASS_$_TypistKeyplaneDrawing
+ _OBJC_IVAR_$_TYHardwareKeyboardAttachment._deliveries
+ _OBJC_IVAR_$_TYHardwareKeyboardAttachment._deliveryQueue
+ _OBJC_IVAR_$_TYHardwareKeyboardAttachment._keyboardDescription
+ _OBJC_IVAR_$_TYHardwareKeyboardAttachment._layoutChange
+ _OBJC_IVAR_$_TYHardwareKeyboardAttachment._service
+ _OBJC_IVAR_$_TYHardwareKeyboardDescription._layout
+ _OBJC_IVAR_$_TYHardwareKeyboardDescription._legacyLanguage
+ _OBJC_IVAR_$_TYHardwareKeyboardDescription._legacyLayoutName
+ _OBJC_IVAR_$_TYHardwareKeyboardDescription._physicalType
+ _OBJC_IVAR_$_TYHardwareKeyboardDescription._region
+ _OBJC_IVAR_$_TYKeyTranslator._deadKeySequences
+ _OBJC_IVAR_$_TYKeyTranslator._layout
+ _OBJC_IVAR_$_TYKeyTranslator._sequences
+ _OBJC_IVAR_$_TYKeyboardLayoutChange._applied
+ _OBJC_IVAR_$_TYKeyboardLayoutChange._enabledSource
+ _OBJC_IVAR_$_TYKeyboardLayoutChange._original
+ _OBJC_IVAR_$_TYKeyboardLayoutChange._ownerBootSession
+ _OBJC_IVAR_$_TYKeyboardLayoutChange._ownerPID
+ _OBJC_IVAR_$_TYKeyboardLayoutChange._ownerStartTime
+ _OBJC_IVAR_$_TYKeyboardLayoutChange._restored
+ _OBJC_IVAR_$_TYKeystroke._advance
+ _OBJC_IVAR_$_TYKeystroke._down
+ _OBJC_IVAR_$_TYKeystroke._key
+ _OBJC_IVAR_$_TYKeystrokePlan._chords
+ _OBJC_IVAR_$_TYKeystrokePlan._keystrokes
+ _OBJC_IVAR_$_TYKeystrokePlan._untypeable
+ _OBJC_IVAR_$_TYSequenceCollector._costs
+ _OBJC_IVAR_$_TYSequenceCollector._deadKeys
+ _OBJC_IVAR_$_TYSequenceCollector._order
+ _OBJC_IVAR_$_TYSequenceCollector._sequences
+ _OBJC_IVAR_$_TYVirtualKeyboardService._cancelled
+ _OBJC_IVAR_$_TYVirtualKeyboardService._dynamicProperties
+ _OBJC_IVAR_$_TYVirtualKeyboardService._opened
+ _OBJC_IVAR_$_TYVirtualKeyboardService._openedSemaphore
+ _OBJC_IVAR_$_TYVirtualKeyboardService._properties
+ _OBJC_IVAR_$_TYVirtualKeyboardService._service
+ _OBJC_IVAR_$_TYVirtualKeyboardService._serviceID
+ _OBJC_IVAR_$_TYVirtualKeyboardService._serviceQueue
+ _OBJC_IVAR_$_TypistDrawnKey._displayString
+ _OBJC_IVAR_$_TypistDrawnKey._drawnStrings
+ _OBJC_IVAR_$_TypistDrawnKey._isDualString
+ _OBJC_IVAR_$_TypistDrawnKey._name
+ _OBJC_IVAR_$_TypistDrawnKey._secondaryDisplayStrings
+ _OBJC_IVAR_$_TypistHWKeyboard._attachment
+ _OBJC_IVAR_$_TypistHWKeyboard._keyboardDescription
+ _OBJC_IVAR_$_TypistHWKeyboard._legacy
+ _OBJC_IVAR_$_TypistKeyplaneDrawing._isAutoShifted
+ _OBJC_IVAR_$_TypistKeyplaneDrawing._isShiftLocked
+ _OBJC_IVAR_$_TypistKeyplaneDrawing._isShifted
+ _OBJC_IVAR_$_TypistKeyplaneDrawing._keyplaneName
+ _OBJC_IVAR_$_TypistKeyplaneDrawing._keys
+ _OBJC_METACLASS_$_TYHardwareKeyboardAttachment
+ _OBJC_METACLASS_$_TYHardwareKeyboardDescription
+ _OBJC_METACLASS_$_TYKeyTranslator
+ _OBJC_METACLASS_$_TYKeyboardLayoutChange
+ _OBJC_METACLASS_$_TYKeystroke
+ _OBJC_METACLASS_$_TYKeystrokePlan
+ _OBJC_METACLASS_$_TYSequenceCollector
+ _OBJC_METACLASS_$_TYVirtualKeyboardService
+ _OBJC_METACLASS_$_TypistDrawnKey
+ _OBJC_METACLASS_$_TypistKeyplaneDrawing
+ _SecTaskCopyValueForEntitlement
+ _SecTaskCreateFromSelf
+ _TIGetLanguageSupportForHardwareKeyboard
+ _TIInputModeGetComponentsFromIdentifier
+ _TIInputModeGetLanguage
+ _TIInputModeGetLanguageWithRegion
+ _TIInputModeGetNormalizedIdentifier
+ _TISCopyCurrentKeyboardLayoutInputSource
+ _TISCreateInputSourceList
+ _TISDisableInputSource
+ _TISEnableInputSource
+ _TISSelectInputSource
+ _TYBootSession
+ _TYCarriedStandardNormalPoint
+ _TYChord
+ _TYCopyInstalledInputSource
+ _TYCurrentInputSourceIdentifier
+ _TYDisableInputSource
+ _TYHardwareKeyboardErrorDomain
+ _TYInputSourceIdentifier
+ _TYInputSourceIsEnabled
+ _TYIsDynamicProperty.keys
+ _TYIsDynamicProperty.onceToken
+ _TYIsTypeableText
+ _TYKeyLayoutIdentifier
+ _TYKeyboardError
+ _TYKeyboardLayoutNameABC
+ _TYKeyboardLayoutNameAutomatic
+ _TYKeyboardLayoutNameBritish
+ _TYKeyboardLayoutNameCurrent
+ _TYKeyboardLayoutNameDvorak
+ _TYKeyboardLayoutNameFrench
+ _TYKeyboardLayoutNameGerman
+ _TYKeyboardLayoutNameUS
+ _TYKeyboardRegionArabic
+ _TYKeyboardRegionBelgian
+ _TYKeyboardRegionBritish
+ _TYKeyboardRegionBulgarian
+ _TYKeyboardRegionCanadianFrench
+ _TYKeyboardRegionCroatian
+ _TYKeyboardRegionCroatianStandard
+ _TYKeyboardRegionCzech
+ _TYKeyboardRegionDanish
+ _TYKeyboardRegionDutch
+ _TYKeyboardRegionFrench
+ _TYKeyboardRegionGerman
+ _TYKeyboardRegionGreek
+ _TYKeyboardRegionHebrew
+ _TYKeyboardRegionHungarian
+ _TYKeyboardRegionIcelandic
+ _TYKeyboardRegionItalian
+ _TYKeyboardRegionJapanese
+ _TYKeyboardRegionKorean
+ _TYKeyboardRegionLatinAmerica
+ _TYKeyboardRegionNorwegian
+ _TYKeyboardRegionPersian
+ _TYKeyboardRegionPolish
+ _TYKeyboardRegionPortuguese
+ _TYKeyboardRegionRomanian
+ _TYKeyboardRegionRussian
+ _TYKeyboardRegionSimplifiedChinese
+ _TYKeyboardRegionSlovak
+ _TYKeyboardRegionSpanish
+ _TYKeyboardRegionSwedish
+ _TYKeyboardRegionSwiss
+ _TYKeyboardRegionTaiwan
+ _TYKeyboardRegionThai
+ _TYKeyboardRegionTurkish
+ _TYKeyboardRegionTurkishQ
+ _TYKeyboardRegionTurkishStandard
+ _TYKeyboardRegionUS
+ _TYKeyboardRegionUSInternational
+ _TYKeyboardRegionUkrainian
+ _TYKeyboardRegionUnknown
+ _TYKeyboardTable
+ _TYLayoutError
+ _TYLegacyAttachment
+ _TYLegacyAttachmentLock
+ _TYLegacyAttachmentLock.lock
+ _TYLegacyAttachmentLock.onceToken
+ _TYMedian
+ _TYPark
+ _TYParkedChanges
+ _TYParkingRecord
+ _TYProcessHasEventDispatchEntitlement.entitled
+ _TYProcessHasEventDispatchEntitlement.onceToken
+ _TYProcessStartTime
+ _TYPublishedServices
+ _TYPublishedServices.onceToken
+ _TYPublishedServices.published
+ _TYStoreParkedChanges
+ _TYVirtualKeyboardIdentifierKey
+ _TYVirtualKeyboardTransport
+ __OBJC_$_CLASS_METHODS_TYHardwareKeyboardAttachment
+ __OBJC_$_CLASS_METHODS_TYHardwareKeyboardDescription
+ __OBJC_$_CLASS_METHODS_TYKeyTranslator
+ __OBJC_$_CLASS_METHODS_TYKeyboardLayoutChange
+ __OBJC_$_CLASS_METHODS_TYVirtualKeyboardService
+ __OBJC_$_CLASS_PROP_LIST_TYHardwareKeyboardDescription
+ __OBJC_$_CLASS_PROP_LIST_TYVirtualKeyboardService
+ __OBJC_$_CLASS_PROP_LIST_TypistHWKeyboard
+ __OBJC_$_INSTANCE_METHODS_TYHardwareKeyboardAttachment
+ __OBJC_$_INSTANCE_METHODS_TYHardwareKeyboardDescription
+ __OBJC_$_INSTANCE_METHODS_TYKeyTranslator
+ __OBJC_$_INSTANCE_METHODS_TYKeyboardLayoutChange
+ __OBJC_$_INSTANCE_METHODS_TYKeystroke
+ __OBJC_$_INSTANCE_METHODS_TYKeystrokePlan
+ __OBJC_$_INSTANCE_METHODS_TYSequenceCollector
+ __OBJC_$_INSTANCE_METHODS_TYVirtualKeyboardService
+ __OBJC_$_INSTANCE_METHODS_TypistDrawnKey
+ __OBJC_$_INSTANCE_METHODS_TypistKeyplaneDrawing
+ __OBJC_$_INSTANCE_VARIABLES_TYHardwareKeyboardAttachment
+ __OBJC_$_INSTANCE_VARIABLES_TYHardwareKeyboardDescription
+ __OBJC_$_INSTANCE_VARIABLES_TYKeyTranslator
+ __OBJC_$_INSTANCE_VARIABLES_TYKeyboardLayoutChange
+ __OBJC_$_INSTANCE_VARIABLES_TYKeystroke
+ __OBJC_$_INSTANCE_VARIABLES_TYKeystrokePlan
+ __OBJC_$_INSTANCE_VARIABLES_TYSequenceCollector
+ __OBJC_$_INSTANCE_VARIABLES_TYVirtualKeyboardService
+ __OBJC_$_INSTANCE_VARIABLES_TypistDrawnKey
+ __OBJC_$_INSTANCE_VARIABLES_TypistKeyplaneDrawing
+ __OBJC_$_PROP_LIST_TYHardwareKeyboardAttachment
+ __OBJC_$_PROP_LIST_TYHardwareKeyboardDescription
+ __OBJC_$_PROP_LIST_TYKeyTranslator
+ __OBJC_$_PROP_LIST_TYKeyboardLayoutChange
+ __OBJC_$_PROP_LIST_TYKeystroke
+ __OBJC_$_PROP_LIST_TYKeystrokePlan
+ __OBJC_$_PROP_LIST_TYSequenceCollector
+ __OBJC_$_PROP_LIST_TYVirtualKeyboardService
+ __OBJC_$_PROP_LIST_TypistDrawnKey
+ __OBJC_$_PROP_LIST_TypistKeyplaneDrawing
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_HIDVirtualEventServiceDelegate
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_NSCopying
+ __OBJC_$_PROTOCOL_METHOD_TYPES_HIDVirtualEventServiceDelegate
+ __OBJC_$_PROTOCOL_METHOD_TYPES_NSCopying
+ __OBJC_$_PROTOCOL_REFS_HIDVirtualEventServiceDelegate
+ __OBJC_CLASS_PROTOCOLS_$_TYHardwareKeyboardDescription
+ __OBJC_CLASS_PROTOCOLS_$_TYVirtualKeyboardService
+ __OBJC_CLASS_RO_$_TYHardwareKeyboardAttachment
+ __OBJC_CLASS_RO_$_TYHardwareKeyboardDescription
+ __OBJC_CLASS_RO_$_TYKeyTranslator
+ __OBJC_CLASS_RO_$_TYKeyboardLayoutChange
+ __OBJC_CLASS_RO_$_TYKeystroke
+ __OBJC_CLASS_RO_$_TYKeystrokePlan
+ __OBJC_CLASS_RO_$_TYSequenceCollector
+ __OBJC_CLASS_RO_$_TYVirtualKeyboardService
+ __OBJC_CLASS_RO_$_TypistDrawnKey
+ __OBJC_CLASS_RO_$_TypistKeyplaneDrawing
+ __OBJC_LABEL_PROTOCOL_$_HIDVirtualEventServiceDelegate
+ __OBJC_LABEL_PROTOCOL_$_NSCopying
+ __OBJC_METACLASS_RO_$_TYHardwareKeyboardAttachment
+ __OBJC_METACLASS_RO_$_TYHardwareKeyboardDescription
+ __OBJC_METACLASS_RO_$_TYKeyTranslator
+ __OBJC_METACLASS_RO_$_TYKeyboardLayoutChange
+ __OBJC_METACLASS_RO_$_TYKeystroke
+ __OBJC_METACLASS_RO_$_TYKeystrokePlan
+ __OBJC_METACLASS_RO_$_TYSequenceCollector
+ __OBJC_METACLASS_RO_$_TYVirtualKeyboardService
+ __OBJC_METACLASS_RO_$_TypistDrawnKey
+ __OBJC_METACLASS_RO_$_TypistKeyplaneDrawing
+ __OBJC_PROTOCOL_$_HIDVirtualEventServiceDelegate
+ __OBJC_PROTOCOL_$_NSCopying
+ ___31+[TYKeyTranslator modifierKeys]_block_invoke
+ ___38-[TypistHWKeyboard usagePairsForPlan:]_block_invoke
+ ___40+[TYKeyTranslator layoutIndependentKeys]_block_invoke
+ ___40+[TYKeyTranslator layoutIndependentKeys]_block_invoke_2
+ ___42-[TypistHWKeyboard playKeystrokesAndWait:]_block_invoke
+ ___43-[TypistHWKeyboard planForText:translator:]_block_invoke
+ ___43-[TypistHWKeyboard planForText:translator:]_block_invoke_2
+ ___44+[TYKeyboardLayoutChange applyLayout:error:]_block_invoke
+ ___44+[TYKeyboardLayoutChange applyLayout:error:]_block_invoke_2
+ ___44+[TYKeyboardLayoutChange checkLayout:error:]_block_invoke
+ ___44+[TYKeyboardLayoutChange selectInputSource:]_block_invoke
+ ___50+[TYKeyTranslator virtualKeyCodesForKeyboardType:]_block_invoke
+ ___50+[TYKeyboardLayoutChange layoutInEffectForRegion:]_block_invoke
+ ___51-[TYHardwareKeyboardAttachment deliver:completion:]_block_invoke
+ ___52-[TYVirtualKeyboardService attachWithTimeout:error:]_block_invoke
+ ___52-[TYVirtualKeyboardService attachWithTimeout:error:]_block_invoke_2
+ ___58+[TYKeyTranslator translatorForLayout:physicalType:error:]_block_invoke
+ ___59+[TYHardwareKeyboardDescription legacyLanguageToLayoutName]_block_invoke
+ ___59+[TYHardwareKeyboardDescription legacyLayoutNameToLanguage]_block_invoke
+ ___59+[TYHardwareKeyboardDescription legacyLayoutNameToLanguage]_block_invoke_2
+ ___59+[TypistKeyboardUtilities(MathUtilities) keyPitchOfPoints:]_block_invoke
+ ___61+[TypistKeyboardUtilities(MathUtilities) actKeyStringForKey:]_block_invoke
+ ___62+[TYHardwareKeyboardDescription legacyLanguageForCountryCode:]_block_invoke
+ ___69+[TYKeyTranslator collectSequencesForLayout:physicalType:into:error:]_block_invoke
+ ___TYCurrentInputSourceIdentifier_block_invoke
+ ___TYDisableInputSource_block_invoke
+ ___TYIsDynamicProperty_block_invoke
+ ___TYLegacyAttachmentLock_block_invoke
+ ___TYProcessHasEventDispatchEntitlement_block_invoke
+ ___TYPublishedServices_block_invoke
+ ___block_descriptor_32_e29_q24?0"NSValue"8"NSValue"16l
+ ___block_descriptor_40_e8_32r_e24_v16?0"NSNotification"8l
+ ___block_descriptor_40_e8_32s_e24_v24?0"NSString"8S16S20l
+ ___block_descriptor_40_e8_32s_e38_B24?0"TYUsagePair"8"NSDictionary"16l
+ ___block_descriptor_40_e8_32s_e5_B8?0l
+ ___block_descriptor_48_e8_32s40r_e5_B8?0l
+ ___block_descriptor_48_e8_32s40r_e8_v12?0B8l
+ ___block_descriptor_48_e8_32s40s_e34_v16?0"<RCPEventStreamComposer>"8l
+ ___block_descriptor_64_e8_32s40s48s56bs_e5_v8?0l
+ ___block_descriptor_64_e8_32s40s_e17_v16?0"NSArray"8l
+ ___block_descriptor_80_e8_32s40s48s56s64s72bs_e52_v56?0"NSString"8{_NSRange=QQ}16{_NSRange=QQ}32^B48l
+ ___copy_helper_block_e8_32s40s
+ ___copy_helper_block_e8_32s40s48s56b
+ ___copy_helper_block_e8_32s40s48s56s64s72b
+ ___destroy_helper_block_e8_32s40s48s56s
+ ___destroy_helper_block_e8_32s40s48s56s64s72s
+ ___error
+ ___kCFBooleanTrue
+ _actKeyStringForKey:.actNames
+ _actKeyStringForKey:.onceToken
+ _description.physicalTypeNames
+ _dispatch_get_global_queue
+ _dispatch_group_wait
+ _erfc
+ _getpid
+ _kDevanagariJaString
+ _kDevanagariKaString
+ _kDevanagariLongIIMatraString
+ _kDevanagariNyaString
+ _kDevanagariShaString
+ _kDevanagariSsaString
+ _kDevanagariTaString
+ _kDevanagariTtaString
+ _kDevanagariTthaString
+ _kTISNotifySelectedKeyboardInputSourceChanged
+ _kTISPropertyInputSourceIsEnabled
+ _kill
+ _layoutIndependentKeys.keys
+ _layoutIndependentKeys.onceToken
+ _legacyLanguageForCountryCode:.map
+ _legacyLanguageForCountryCode:.onceToken
+ _legacyLanguageToLayoutName.map
+ _legacyLanguageToLayoutName.onceToken
+ _legacyLayoutNameToLanguage.map
+ _legacyLayoutNameToLanguage.onceToken
+ _mach_absolute_time
+ _mach_timebase_info
+ _mach_wait_until
+ _modifierKeys.modifiers
+ _modifierKeys.onceToken
+ _objc_loadWeakRetained
+ _objc_msgSend$UUID
+ _objc_msgSend$UUIDString
+ _objc_msgSend$actKeyStringForKey:
+ _objc_msgSend$activate
+ _objc_msgSend$addEntriesFromDictionary:
+ _objc_msgSend$addObserverForName:object:queue:usingBlock:
+ _objc_msgSend$advance
+ _objc_msgSend$anyKeyboardAttached
+ _objc_msgSend$applied
+ _objc_msgSend$applyACTErrorFromGenerator:toPoint:key:rect:scale:keyboardToScreen:
+ _objc_msgSend$applyLayout:error:
+ _objc_msgSend$array
+ _objc_msgSend$arrayByAddingObject:
+ _objc_msgSend$attach:
+ _objc_msgSend$attachHardwareKeyboardWithDescription:error:
+ _objc_msgSend$attachLegacy:
+ _objc_msgSend$attachWithTimeout:error:
+ _objc_msgSend$attachment
+ _objc_msgSend$bytes
+ _objc_msgSend$cancel
+ _objc_msgSend$cancelled
+ _objc_msgSend$checkLayout:error:
+ _objc_msgSend$chordDescription
+ _objc_msgSend$chords
+ _objc_msgSend$collectSequencesForLayout:physicalType:into:error:
+ _objc_msgSend$conjunctLigatureTypeForFirstConsonant:secondConsonant:
+ _objc_msgSend$costs
+ _objc_msgSend$countryCode
+ _objc_msgSend$currentAttachment
+ _objc_msgSend$deadKeySequenceForCharacter:
+ _objc_msgSend$deadKeySequences
+ _objc_msgSend$deadKeys
+ _objc_msgSend$defaultCenter
+ _objc_msgSend$defaultPhysicalTypeForRegion:
+ _objc_msgSend$deliver:completion:
+ _objc_msgSend$deliveries
+ _objc_msgSend$deliveryQueue
+ _objc_msgSend$descriptionForLegacyLanguage:
+ _objc_msgSend$descriptionWithRegion:
+ _objc_msgSend$descriptionWithRegion:layout:
+ _objc_msgSend$descriptionWithRegion:physicalType:layout:
+ _objc_msgSend$detach:
+ _objc_msgSend$detachWithTimeout:error:
+ _objc_msgSend$dictionary
+ _objc_msgSend$dispatchEvent:
+ _objc_msgSend$dispatchKeyWithUsagePage:usage:down:
+ _objc_msgSend$displayString
+ _objc_msgSend$down
+ _objc_msgSend$drawnStrings
+ _objc_msgSend$dynamicProperties
+ _objc_msgSend$enabledSource
+ _objc_msgSend$errorForKeyString:rect:
+ _objc_msgSend$errorVector
+ _objc_msgSend$errorWithDomain:code:userInfo:
+ _objc_msgSend$eventSystemKeyboards
+ _objc_msgSend$filteredArrayUsingPredicate:
+ _objc_msgSend$firstObject
+ _objc_msgSend$foreignEventSystemKeyboards
+ _objc_msgSend$generateGaussianPointWithMean:andSigma:carry:
+ _objc_msgSend$generateThumbArcPointForKeyCenter:reference:errorScale:overextensionRate:crampingRate:millimetresPerPoint:carry:
+ _objc_msgSend$generateThumbReachPointForKeyCenter:reference:errorScale:millimetresPerPoint:carry:
+ _objc_msgSend$generateTwoThumbArcPointForKeyCenter:leftReference:rightReference:errorScale:overextensionRate:crampingRate:millimetresPerPoint:carry:
+ _objc_msgSend$generateUniformPointWithMean:andBounds:carry:
+ _objc_msgSend$hash
+ _objc_msgSend$initWithDescription:
+ _objc_msgSend$initWithLayout:physicalType:learned:
+ _objc_msgSend$initWithProperties:
+ _objc_msgSend$initWithRegion:physicalType:layout:
+ _objc_msgSend$insertObject:atIndex:
+ _objc_msgSend$intersectsSet:
+ _objc_msgSend$invertedSet
+ _objc_msgSend$isAttached
+ _objc_msgSend$isDualString
+ _objc_msgSend$isStillInEffect
+ _objc_msgSend$joinLegacyAttachment
+ _objc_msgSend$key
+ _objc_msgSend$key:down:advance:
+ _objc_msgSend$keyboardDescription
+ _objc_msgSend$keystrokes
+ _objc_msgSend$knownRegions
+ _objc_msgSend$layout
+ _objc_msgSend$layoutChange
+ _objc_msgSend$layoutInEffectForRegion:
+ _objc_msgSend$layoutIndependentKeys
+ _objc_msgSend$legacy
+ _objc_msgSend$legacyLanguage
+ _objc_msgSend$legacyLanguageForCountryCode:
+ _objc_msgSend$legacyLanguageToLayoutName
+ _objc_msgSend$legacyLayoutName
+ _objc_msgSend$legacyLayoutNameToLanguage
+ _objc_msgSend$localizedDescription
+ _objc_msgSend$macKeyboardTypeForPhysicalType:
+ _objc_msgSend$modifierKeys
+ _objc_msgSend$name
+ _objc_msgSend$notAttachedError
+ _objc_msgSend$offer:forText:
+ _objc_msgSend$opened
+ _objc_msgSend$openedSemaphore
+ _objc_msgSend$order
+ _objc_msgSend$original
+ _objc_msgSend$ownerBootSession
+ _objc_msgSend$ownerPID
+ _objc_msgSend$ownerStartTime
+ _objc_msgSend$paddedFrameForKey:
+ _objc_msgSend$physicalType
+ _objc_msgSend$planForText:translator:
+ _objc_msgSend$playKeystrokesAndWait:
+ _objc_msgSend$predicateWithBlock:
+ _objc_msgSend$properties
+ _objc_msgSend$publishedIdentifiers
+ _objc_msgSend$rangeOfCharacterFromSet:
+ _objc_msgSend$rangeOfComposedCharacterSequenceAtIndex:
+ _objc_msgSend$region
+ _objc_msgSend$removeAllObjects
+ _objc_msgSend$removeObject:
+ _objc_msgSend$removeObjectForKey:
+ _objc_msgSend$removeObserver:
+ _objc_msgSend$restore:
+ _objc_msgSend$restoreStrandedChanges
+ _objc_msgSend$restored
+ _objc_msgSend$reverseObjectEnumerator
+ _objc_msgSend$scanUnsignedLongLong:
+ _objc_msgSend$scannerWithString:
+ _objc_msgSend$secondaryDisplayStrings
+ _objc_msgSend$selectInputSource:
+ _objc_msgSend$sequenceForCharacter:
+ _objc_msgSend$sequences
+ _objc_msgSend$service
+ _objc_msgSend$serviceID
+ _objc_msgSend$servicePropertiesForDescription:
+ _objc_msgSend$serviceQueue
+ _objc_msgSend$set
+ _objc_msgSend$setAdvance:
+ _objc_msgSend$setApplied:
+ _objc_msgSend$setAttachment:
+ _objc_msgSend$setCancelHandler:
+ _objc_msgSend$setCancelled:
+ _objc_msgSend$setCurrentAttachment:
+ _objc_msgSend$setDeadKeySequences:
+ _objc_msgSend$setDelegate:
+ _objc_msgSend$setDispatchQueue:
+ _objc_msgSend$setDown:
+ _objc_msgSend$setEnabledSource:
+ _objc_msgSend$setKey:
+ _objc_msgSend$setLayoutChange:
+ _objc_msgSend$setOpened:
+ _objc_msgSend$setOpenedSemaphore:
+ _objc_msgSend$setOrder:
+ _objc_msgSend$setOriginal:
+ _objc_msgSend$setOwnerBootSession:
+ _objc_msgSend$setOwnerPID:
+ _objc_msgSend$setOwnerStartTime:
+ _objc_msgSend$setRestored:
+ _objc_msgSend$setService:
+ _objc_msgSend$setServiceID:
+ _objc_msgSend$setWithObjects:
+ _objc_msgSend$sortUsingSelector:
+ _objc_msgSend$sortedArrayUsingComparator:
+ _objc_msgSend$string
+ _objc_msgSend$stringByAppendingString:
+ _objc_msgSend$timeIntervalSinceNow
+ _objc_msgSend$translator:
+ _objc_msgSend$translatorForLayout:physicalType:error:
+ _objc_msgSend$uniformRandomNumber
+ _objc_msgSend$untypeable
+ _objc_msgSend$usagePairsForPlan:
+ _objc_msgSend$virtualKeyCodesForKeyboardType:
+ _objc_msgSend$wait:
+ _objc_msgSend$waitForDeliveries
+ _objc_msgSend$weakObjectsHashTable
+ _objc_storeWeak
+ _objc_sync_enter
+ _objc_sync_exit
+ _sysctl
+ _sysctlbyname
+ _translatorForLayout:physicalType:error:.cache
+ _translatorForLayout:physicalType:error:.onceToken
+ _virtualKeyCodesForKeyboardType:.ansi
+ _virtualKeyCodesForKeyboardType:.iso
+ _virtualKeyCodesForKeyboardType:.onceToken
- +[TypistHWKeyboard _attachedKeyboardLayoutMatchesLanguage:]
- +[TypistHWKeyboard _convertHIDKeyboardTypeToGSKeyboardType:]
- +[TypistHWKeyboard _convertKeyboardLanguageToHIDCountryCode:]
- +[TypistHWKeyboard _convertKeyboardLanguageToHIDKeyboardType:]
- +[TypistHWKeyboard_Deprecated GSEventMaskToKeyboardMask:]
- +[TypistHWKeyboard_Deprecated _convertCountryCodeToHIDKeyboardType:]
- +[TypistHWKeyboard_Deprecated _convertGSKeyboardTypeToIOHIDKeyboardType:]
- +[TypistHWKeyboard_Deprecated _convertHIDKeyboardTypeToGSKeyboardType:]
- +[TypistHWKeyboard_Deprecated _determineAppropriatePropertyDictionaryForHWModelStr:]
- +[TypistHWKeyboard_Deprecated _getModifierMaskMap]
- +[TypistHWKeyboard_Deprecated keyboardCountryCodes]
- +[TypistHWKeyboard_Deprecated modifierCharMap]
- +[TypistKeyboard typeStringOnHardwareKeyboard:withLanguage:]
- -[TypistHWKeyboard _convertHIDKeyboardTypeToEventKBDType]
- -[TypistHWKeyboard _generateKeystrokeStream:appendTypeInterval:]
- -[TypistHWKeyboard _getModifierMaskMap]
- -[TypistHWKeyboard _insertCharacterForKeyCode:logOutput:]
- -[TypistHWKeyboard _insertKey:logOutput:]
- -[TypistHWKeyboard _insertStaticKeys]
- -[TypistHWKeyboard _setupCharacterToKeycodeMap]
- -[TypistHWKeyboard characterToKeycodeMap]
- -[TypistHWKeyboard dealloc]
- -[TypistHWKeyboard defaultLanguageLocaleForKeyboardLanguage:]
- -[TypistHWKeyboard generateKeystrokeStream:]
- -[TypistHWKeyboard gestaltKeyboardType]
- -[TypistHWKeyboard getHIDKeyboardType]
- -[TypistHWKeyboard hardwareKeyboard]
- -[TypistHWKeyboard hidKeyboardType]
- -[TypistHWKeyboard keyboardCountryCode]
- -[TypistHWKeyboard keyboardLanguageString]
- -[TypistHWKeyboard keyboardLanguage]
- -[TypistHWKeyboard modifierCharMap]
- -[TypistHWKeyboard setCharacterToKeycodeMap:]
- -[TypistHWKeyboard setGestaltKeyboardType:]
- -[TypistHWKeyboard setHardwareKeyboard:]
- -[TypistHWKeyboard setHidKeyboardType:]
- -[TypistHWKeyboard setKeyboardCountryCode:]
- -[TypistHWKeyboard setKeyboardLanguage:]
- -[TypistHWKeyboard setKeyboardLanguageString:]
- -[TypistHWKeyboard setModifierCharMap:]
- -[TypistHWKeyboard setModifierCharMap]
- -[TypistHWKeyboard setUsagePage:]
- -[TypistHWKeyboard usagePage]
- -[TypistHWKeyboard_Deprecated .cxx_destruct]
- -[TypistHWKeyboard_Deprecated TypistHWKeyboardQueue]
- -[TypistHWKeyboard_Deprecated _insertKey:gsKeyInfo:]
- -[TypistHWKeyboard_Deprecated _setupCharacterToKeycodeMap]
- -[TypistHWKeyboard_Deprecated characterToKeycodeMap]
- -[TypistHWKeyboard_Deprecated detach:]
- -[TypistHWKeyboard_Deprecated emulatedKeyboard]
- -[TypistHWKeyboard_Deprecated emulatedModel]
- -[TypistHWKeyboard_Deprecated generateKeystrokeStream:]
- -[TypistHWKeyboard_Deprecated generateKeystrokeStream:position:]
- -[TypistHWKeyboard_Deprecated group]
- -[TypistHWKeyboard_Deprecated hardwareKeyboard]
- -[TypistHWKeyboard_Deprecated hidKeyboardType]
- -[TypistHWKeyboard_Deprecated initWithCountryCode:]
- -[TypistHWKeyboard_Deprecated initWithCountryCode:andPropertyDictionaryAtPath:]
- -[TypistHWKeyboard_Deprecated keyboardCountryCode]
- -[TypistHWKeyboard_Deprecated pressAndHoldKey:completion:]
- -[TypistHWKeyboard_Deprecated releaseKeyPressWithCompletion:]
- -[TypistHWKeyboard_Deprecated setCharacterToKeycodeMap:]
- -[TypistHWKeyboard_Deprecated setEmulatedKeyboard:]
- -[TypistHWKeyboard_Deprecated setEmulatedModel:]
- -[TypistHWKeyboard_Deprecated setGroup:]
- -[TypistHWKeyboard_Deprecated setHardwareKeyboard:]
- -[TypistHWKeyboard_Deprecated setHidKeyboardType:]
- -[TypistHWKeyboard_Deprecated setKeyboardCountryCode:]
- -[TypistHWKeyboard_Deprecated setTypeInterval:]
- -[TypistHWKeyboard_Deprecated setTypistHWKeyboardQueue:]
- -[TypistHWKeyboard_Deprecated typeInterval]
- -[TypistHWKeyboard_Deprecated typeKeyStrokeStream:]
- -[TypistHWKeyboard_Deprecated typeString:completion:]
- -[TypistKeyboard attachHardwareKeyboardWithCountryCode:]
- GCC_except_table35
- _CFDataGetBytePtr
- _CFNotificationCenterAddObserver
- _CFNotificationCenterGetDarwinNotifyCenter
- _CFNotificationCenterRemoveEveryObserver
- _CFRunLoopGetMain
- _GSEventSetHardwareKeyboardAttached
- _GSEventSetHardwareKeyboardAttachedWithCountryCodeAndType
- _GSKeyboardCreate
- _GSKeyboardHWKeyboardNormalizeInput
- _GSKeyboardRelease
- _GSKeyboardTranslateKeyExtended
- _IOHIDUserDeviceCreate
- _IOHIDUserDeviceHandleReport
- _IOHIDUserDeviceScheduleWithRunLoop
- _IOHIDUserDeviceUnscheduleFromRunLoop
- _KBGetLayoutType
- _LMGetKbdType
- _OBJC_CLASS_$_TypistHWKeyboard_Deprecated
- _OBJC_IVAR_$_TypistHWKeyboard._characterToKeycodeMap
- _OBJC_IVAR_$_TypistHWKeyboard._gestaltKeyboardType
- _OBJC_IVAR_$_TypistHWKeyboard._hardwareKeyboard
- _OBJC_IVAR_$_TypistHWKeyboard._hidKeyboardType
- _OBJC_IVAR_$_TypistHWKeyboard._keyboardCountryCode
- _OBJC_IVAR_$_TypistHWKeyboard._keyboardLanguage
- _OBJC_IVAR_$_TypistHWKeyboard._keyboardLanguageString
- _OBJC_IVAR_$_TypistHWKeyboard._modifierCharMap
- _OBJC_IVAR_$_TypistHWKeyboard._usagePage
- _OBJC_IVAR_$_TypistHWKeyboard_Deprecated._TypistHWKeyboardQueue
- _OBJC_IVAR_$_TypistHWKeyboard_Deprecated._characterToKeycodeMap
- _OBJC_IVAR_$_TypistHWKeyboard_Deprecated._emulatedKeyboard
- _OBJC_IVAR_$_TypistHWKeyboard_Deprecated._emulatedModel
- _OBJC_IVAR_$_TypistHWKeyboard_Deprecated._group
- _OBJC_IVAR_$_TypistHWKeyboard_Deprecated._hardwareKeyboard
- _OBJC_IVAR_$_TypistHWKeyboard_Deprecated._hidKeyboardType
- _OBJC_IVAR_$_TypistHWKeyboard_Deprecated._keyboardCountryCode
- _OBJC_IVAR_$_TypistHWKeyboard_Deprecated._typeInterval
- _OBJC_METACLASS_$_TypistHWKeyboard_Deprecated
- _TISCopyInputSourceRefForInputSourceID
- __AXSFullKeyboardAccessEnabled
- __OBJC_$_CLASS_METHODS_TypistHWKeyboard_Deprecated
- __OBJC_$_INSTANCE_METHODS_TypistHWKeyboard_Deprecated
- __OBJC_$_INSTANCE_VARIABLES_TypistHWKeyboard_Deprecated
- __OBJC_$_PROP_LIST_TypistHWKeyboard_Deprecated
- __OBJC_CLASS_RO_$_TypistHWKeyboard_Deprecated
- __OBJC_METACLASS_RO_$_TypistHWKeyboard_Deprecated
- ___33-[TypistHWKeyboard pressKeycode:]_block_invoke
- ___34-[TypistHWKeyboard pressKeycodes:]_block_invoke
- ___37-[TypistHWKeyboard initWithLanguage:]_block_invoke
- ___38-[TypistHWKeyboard_Deprecated detach:]_block_invoke
- ___38-[TypistHWKeyboard_Deprecated detach:]_block_invoke_2
- ___39-[TypistHWKeyboard _getModifierMaskMap]_block_invoke
- ___39-[TypistHWKeyboard _usagePairsForText:]_block_invoke
- ___42+[TypistHWKeyboard keyboardLayoutValueMap]_block_invoke
- ___43+[TypistHWKeyboard hidKeyCodeToANSIKeyCode]_block_invoke
- ___44+[TypistHWKeyboard keyboardLanguageValueMap]_block_invoke
- ___44+[TypistHWKeyboard keyboardLanguageValueMap]_block_invoke_2
- ___46+[TypistHWKeyboard_Deprecated modifierCharMap]_block_invoke
- ___51+[TypistHWKeyboard_Deprecated keyboardCountryCodes]_block_invoke
- ___52+[TypistHWKeyboard convertHIDCountryCodeToLanguage:]_block_invoke
- ___53-[TypistHWKeyboard_Deprecated typeString:completion:]_block_invoke
- ___53-[TypistHWKeyboard_Deprecated typeString:completion:]_block_invoke_2
- ___58-[TypistHWKeyboard_Deprecated pressAndHoldKey:completion:]_block_invoke
- ___58-[TypistHWKeyboard_Deprecated pressAndHoldKey:completion:]_block_invoke_2
- ___61+[TypistHWKeyboard _convertKeyboardLanguageToHIDCountryCode:]_block_invoke
- ___61-[TypistHWKeyboard defaultLanguageLocaleForKeyboardLanguage:]_block_invoke
- ___61-[TypistHWKeyboard_Deprecated releaseKeyPressWithCompletion:]_block_invoke
- ___61-[TypistHWKeyboard_Deprecated releaseKeyPressWithCompletion:]_block_invoke_2
- ___70-[TypistHWKeyboard pressAndHoldKeys:forDuration:withValidation:after:]_block_invoke
- ___79-[TypistHWKeyboard_Deprecated initWithCountryCode:andPropertyDictionaryAtPath:]_block_invoke
- ___block_descriptor_42_e8_32s_e34_v16?0"<RCPEventStreamComposer>"8l
- ___block_descriptor_48_e8_32s40bs_e5_v8?0l
- ___block_descriptor_56_e8_32s40s48bs_e5_v8?0l
- ___block_descriptor_64_e8_32s40s48r_e34_v16?0"<RCPEventStreamComposer>"8l
- ___block_descriptor_72_e8_32s40r48r56r64r_e5_v8?0l
- ___block_descriptor_72_e8_32s40s48s56s64r_e34_v16?0"<RCPEventStreamComposer>"8l
- ___copy_helper_block_e8_32s40b
- ___copy_helper_block_e8_32s40r48r56r64r
- ___copy_helper_block_e8_32s40s48b
- ___copy_helper_block_e8_32s40s48r
- ___copy_helper_block_e8_32s40s48s56s64r
- ___destroy_helper_block_e8_32s40r48r56r64r
- ___destroy_helper_block_e8_32s40s48r
- ___destroy_helper_block_e8_32s40s48s
- ___destroy_helper_block_e8_32s40s48s56s64r
- __convertKeyboardLanguageToHIDCountryCode:.countryCodeMap
- __convertKeyboardLanguageToHIDCountryCode:.onceToken
- __getModifierMaskMap.modifierMaskMapDictionary
- __getModifierMaskMap.modifierMaskMapToken
- __setModifierCharMap
- _convertHIDCountryCodeToLanguage:.countryCodeMap
- _convertHIDCountryCodeToLanguage:.onceToken
- _defaultLanguageLocaleForKeyboardLanguage:.keyboardLanguageToLocaleMap
- _defaultLanguageLocaleForKeyboardLanguage:.onceToken
- _dispatch_after
- _dispatch_group_notify
- _dispatch_queue_attr_make_with_qos_class
- _dispatch_time
- _free
- _hidKeyCodeToANSIKeyCode.hwHIDToVKANSIMap
- _hidKeyCodeToANSIKeyCode.onceToken
- _kAXSFullKeyboardAccessEnabledNotification
- _kCFRunLoopDefaultMode
- _keyboardCountryCodes.keyboardCountryCodes
- _keyboardCountryCodes.onceToken
- _keyboardLanguageValueMap.layoutMap
- _keyboardLanguageValueMap.onceToken
- _keyboardLayoutValueMap.countryCodeMap
- _keyboardLayoutValueMap.onceToken
- _malloc_type_calloc
- _modifierCharMap.modifierCharMap
- _modifierCharMap.onceToken
- _objc_msgSend$TypistHWKeyboardQueue
- _objc_msgSend$_attachedKeyboardLayoutMatchesLanguage:
- _objc_msgSend$_convertCountryCodeToHIDKeyboardType:
- _objc_msgSend$_convertHIDKeyboardTypeToEventKBDType
- _objc_msgSend$_convertHIDKeyboardTypeToGSKeyboardType:
- _objc_msgSend$_convertKeyboardLanguageToHIDCountryCode:
- _objc_msgSend$_convertKeyboardLanguageToHIDKeyboardType:
- _objc_msgSend$_getModifierMaskMap
- _objc_msgSend$_insertCharacterForKeyCode:logOutput:
- _objc_msgSend$_insertKey:gsKeyInfo:
- _objc_msgSend$_insertKey:logOutput:
- _objc_msgSend$_insertStaticKeys
- _objc_msgSend$_setupCharacterToKeycodeMap
- _objc_msgSend$bundleForClass:
- _objc_msgSend$caseInsensitiveCompare:
- _objc_msgSend$characterToKeycodeMap
- _objc_msgSend$convertHIDCountryCodeToLanguage:
- _objc_msgSend$defaultLanguageLocaleForKeyboardLanguage:
- _objc_msgSend$detach
- _objc_msgSend$dictionaryWithDictionary:
- _objc_msgSend$emulatedKeyboard
- _objc_msgSend$generateEventStream:
- _objc_msgSend$generateGaussianPointWithMean:andSigma:
- _objc_msgSend$generateKeystrokeStream:
- _objc_msgSend$generateKeystrokeStream:position:
- _objc_msgSend$generateThumbArcPointForKeyCenter:reference:errorScale:overextensionRate:crampingRate:millimetresPerPoint:
- _objc_msgSend$gestaltKeyboardType
- _objc_msgSend$getHIDKeyboardType
- _objc_msgSend$graphemeAtIndex:
- _objc_msgSend$group
- _objc_msgSend$hidKeyCodeToANSIKeyCode
- _objc_msgSend$hidKeyboardType
- _objc_msgSend$initWithContentsOfFile:
- _objc_msgSend$initWithCountryCode:andPropertyDictionaryAtPath:
- _objc_msgSend$initWithFormat:
- _objc_msgSend$keyboardCountryCode
- _objc_msgSend$keyboardLanguageString
- _objc_msgSend$keyboardLanguageValueMap
- _objc_msgSend$keyboardLayoutValueMap
- _objc_msgSend$launchRecapWithSyntheticEventStream:
- _objc_msgSend$modifierCharMap
- _objc_msgSend$pathForResource:ofType:
- _objc_msgSend$removeLastObject
- _objc_msgSend$setCharacterToKeycodeMap:
- _objc_msgSend$setEmulatedKeyboard:
- _objc_msgSend$setEmulatedModel:
- _objc_msgSend$setGestaltKeyboardType:
- _objc_msgSend$setGroup:
- _objc_msgSend$setHidKeyboardType:
- _objc_msgSend$setKeyboardCountryCode:
- _objc_msgSend$setKeyboardLanguage:
- _objc_msgSend$setKeyboardLanguageString:
- _objc_msgSend$setModifierCharMap
- _objc_msgSend$setModifierCharMap:
- _objc_msgSend$setPropertyDictionaryString:
- _objc_msgSend$setTypistHWKeyboardQueue:
- _objc_msgSend$setValue:forKey:
- _objc_msgSend$tearDownRecapInlinePlayer
- _objc_msgSend$typeKeyStrokeStream:
CStrings:
+ "\x03"
+ "\r"
+ "\x1b"
+ " legacy %@"
+ "%@ (waited %.2fs)."
+ "%@ did not become the selected input source within %.1fs."
+ "%@|%ld"
+ "4"
+ "<%@ %@ %@ layout %@%@>"
+ "ANSI"
+ "Authenticated"
+ "Automatic"
+ "B24@?0@\"TYUsagePair\"8@\"NSDictionary\"16"
+ "B8@?0"
+ "BatchInterval"
+ "Could not put back %@ after %@."
+ "Croatian - Standard"
+ "Current"
+ "Delete"
+ "Detaching the hardware keyboard failed: %@"
+ "DeviceOpenedByEventSystem"
+ "DeviceUsagePairs"
+ "Dvorak"
+ "HIDSubinterfaceID"
+ "ISO"
+ "JIS"
+ "LastActivityTimestamp"
+ "MatchedModes"
+ "More"
+ "No hardware keyboard attached: unrecognized keyboard language %@."
+ "No hardware keyboard description was given."
+ "No keyboard language has been provided."
+ "No keyboard layout %@ is installed."
+ "PreserveTimestamp"
+ "Product"
+ "Recap"
+ "Shift"
+ "TYHardwareKeyboardErrorDomain"
+ "TYParkedHardwareKeyboardLayoutChanges"
+ "TYUntypeableCharacters"
+ "The event system did not open the virtual keyboard service"
+ "The event system did not open the virtual keyboard service. This process holds neither com.apple.private.hid.client.event-dispatch nor its .internal twin, which publishing a virtual HID service requires"
+ "The hardware keyboard for keyboard language %@ did not attach: %@"
+ "The input source %@ has no Unicode key layout data."
+ "The keyboard %@ is not attached."
+ "The layout %@ cannot type [%@]."
+ "The system reports no keyboard layout in effect."
+ "Transport"
+ "Typist"
+ "Typist Virtual Keyboard"
+ "TypistHWKeyboard - pressKeycode: [%u] -> %@"
+ "TypistHWKeyboard - pressKeycodes: skipping a row without a page and usage: %@"
+ "TypistKeyboardIdentifier"
+ "US"
+ "US International Keyboard"
+ "Unrecognized Keyboard Language Identifier (%@)"
+ "YES"
+ "[TYKeyTranslator]: %@ (physical type %ld) types %lu characters"
+ "[TYKeyboardLayoutChange]: %@ is selected but kTISNotifySelectedKeyboardInputSourceChanged did not arrive."
+ "[TYKeyboardLayoutChange]: Could not disable %@, which a process that is gone enabled."
+ "[TYKeyboardLayoutChange]: Could not restore a stranded layout change: %@"
+ "[TYKeyboardLayoutChange]: Dropping a layout change a process that is gone left; the setting changed since: %@"
+ "[TYKeyboardLayoutChange]: Restoring a layout change a process that is gone left: %@"
+ "[TYKeyboardLayoutChange]: Selecting %@ (was %@, enabling it: %@)"
+ "[TYVirtualKeyboardService]: Attached keyboard service 0x%llx %@"
+ "[TYVirtualKeyboardService]: Detached keyboard service 0x%llx"
+ "[TYVirtualKeyboardService]: Service cancelled."
+ "[TYVirtualKeyboardService]: The event system set %@ = %@"
+ "[TypistHWKeyboard - pressAndHoldKeys]: %@ is not a key of %@; skipped."
+ "[TypistHWKeyboard - pressAndHoldKeys]: Generating events -- [(%@)]"
+ "[TypistHWKeyboard - typeString]: Typing -- [%@]"
+ "[TypistHWKeyboard]: %@"
+ "[TypistHWKeyboard]: Detach failed: %@"
+ "[TypistHWKeyboard]: Keyboard %@"
+ "[TypistHWKeyboard]: No key map for %@: %@"
+ "[TypistHWKeyboard]: Replacing the attached legacy keyboard %@ with %@"
+ "[TypistHWKeyboard]: The attached keyboard's language %@ has no legacy keyboard language number."
+ "[TypistHWKeyboard]: The keyboard for legacy language %@ did not attach: %@"
+ "[TypistHWKeyboard]: The layout %@ cannot type [%@]; skipped."
+ "[TypistHWKeyboard]: pressAndHoldKeys: %@"
+ "[TypistHWKeyboard]: pressKeycode: %@"
+ "[TypistHWKeyboard]: pressKeycodes: %@"
+ "[TypistHWKeyboard]: typeString: %@"
+ "[TypistHWKeyboard]: typeString: no key map for %@: %@"
+ "]["
+ "applied"
+ "boot"
+ "com.apple.TypistFramework"
+ "com.apple.TypistFramework.TYVirtualKeyboardService"
+ "com.apple.TypistFramework.TypistHWKeyboard.delivery"
+ "com.apple.keylayout."
+ "com.apple.private.hid.client.event-dispatch"
+ "com.apple.private.hid.client.event-dispatch.internal"
+ "displayString"
+ "drawnStrings"
+ "enabledSource"
+ "hw"
+ "isAutoShifted"
+ "isDualString"
+ "isShiftLocked"
+ "isShifted"
+ "kern.bootsessionuuid"
+ "keyplaneName"
+ "keys"
+ "original"
+ "paddedFrame"
+ "pid"
+ "q24@?0@\"NSValue\"8@\"NSValue\"16"
+ "secondaryDisplayStrings"
+ "start"
+ "v12@?0B8"
+ "v16@?0@\"NSArray\"8"
+ "v16@?0@\"NSNotification\"8"
+ "v24@?0@\"NSString\"8S16S20"
+ "\x7f"
+ "क"
+ "ज"
+ "ञ"
+ "ट"
+ "ठ"
+ "त"
+ "श"
+ "ष"
+ "ी"
+ "\uf728"
+ "\uf729"
+ "\uf72b"
+ "\uf72c"
+ "\uf72d"
+ "\uf739"
+ "\uf746"
- " %@ wait %@ "
- "### Translated Keys ###\n%@"
- "%@ is not a known character for this layout"
- "(%@)"
- "/%@"
- "B249"
- "B259"
- "Canada_Bi"
- "Denmark"
- "Detaching hardware keyboard. Tearing down recapInlineplayer."
- "Exiting deatch"
- "Finnish"
- "France"
- "French-Canadian"
- "G"
- "Generating hardware keystroke stream for input: [%@]"
- "Germany"
- "HWKeyboardEumlator: Layout: %@, keyboardType: %u"
- "Hardware keystroke stream: %@"
- "Italian"
- "J120"
- "J121"
- "J127"
- "J128"
- "J207"
- "J208"
- "J210"
- "J211"
- "J217"
- "J218"
- "J317"
- "J317x"
- "J318"
- "J318x"
- "J320"
- "J321"
- "J96"
- "J97"
- "J98A"
- "J99A"
- "Japan"
- "Keyboard"
- "Keyboard language set to [%@ - %@]"
- "Korea"
- "Latin-American"
- "Netherland"
- "No hardware keyboard reference is attached. It may have been detached."
- "Norway"
- "Portugal"
- "R119"
- "R88"
- "R98"
- "Russia"
- "Setting hidKeyboardType: [%u - %@]"
- "Slovakian"
- "Spain"
- "Sweden"
- "Switzerland"
- "Switzerland_Ge"
- "TISCopyInputSourceRefForInputSourceID failed to return an input layout [%@] for language [%@]."
- "TISGetInputSourceProperty failed to get a layout for the currently attached keyboard: returned layoutInputSourceID: [%@]. Attempting a default value..."
- "TISGetInputSourceProperty failed to get layout for the currently attached keyboard. Attempting to find a default..."
- "Taiwan"
- "TurkeyF"
- "TurkeyQ"
- "TypistHWKeyboard - Warning: An attached keyboard with a physical layout different to the one specified at init was found. The embedded language code will be used and the specified value will be overwritten."
- "TypistHWKeyboard - pressKeycode: event stream generated for input: [%ui] → %ui,%ui"
- "TypistHWKeyboard.queue"
- "TypistHWKeyboard: Generated usage pairs with %fs pressDuration, %fs typeInterval"
- "TypistHWKeyboard: _AXSFullKeyboardAccessEnabled: %@"
- "UK-English"
- "US-English"
- "Unable to attach hardware keyboard with language %@"
- "YES - Tab key is treated as modifier"
- "[TypistHWKeyboard - pressAndHoldKeys]: Generating events -- [%@]"
- "[TypistHWKeyboard]: No keyboard language has been provided."
- "[TypistHWKeyboard]: Unrecognized Keyboard Language Identifier (%@)"
- "bx %@"
- "com.apple.keylayout.ABC"
- "com.apple.keylayout.Arabic"
- "com.apple.keylayout.Belgian"
- "com.apple.keylayout.Brazilian-Pro"
- "com.apple.keylayout.British"
- "com.apple.keylayout.Bulgarian"
- "com.apple.keylayout.Canadian-CSA"
- "com.apple.keylayout.Croatian"
- "com.apple.keylayout.Croatian-Standard"
- "com.apple.keylayout.Czech"
- "com.apple.keylayout.Danish"
- "com.apple.keylayout.Dutch"
- "com.apple.keylayout.French"
- "com.apple.keylayout.German"
- "com.apple.keylayout.Greek"
- "com.apple.keylayout.Hebrew"
- "com.apple.keylayout.Hungarian"
- "com.apple.keylayout.Icelandic"
- "com.apple.keylayout.Italian-Pro"
- "com.apple.keylayout.Norwegian"
- "com.apple.keylayout.Persian"
- "com.apple.keylayout.PolishPro"
- "com.apple.keylayout.Romanian"
- "com.apple.keylayout.Russian"
- "com.apple.keylayout.Slovak"
- "com.apple.keylayout.Spanish-ISO"
- "com.apple.keylayout.Swedish-Pro"
- "com.apple.keylayout.SwissGerman"
- "com.apple.keylayout.Thai"
- "com.apple.keylayout.Turkish-QWERTY-PC"
- "com.apple.keylayout.Turkish-Standard"
- "com.apple.keylayout.US"
- "com.apple.keylayout.Ukrainian"
- "globeKey"
- "hardwareKeyboard"
- "kIOHIDStandardTypeANSI"
- "kIOHIDStandardTypeISO"
- "kIOHIDStandardTypeJIS"
- "kIOHIDStandardTypeUnspecified"
- "keyCode"
- "keyCode: %#x, characters: %@, unmodifiedCharacters: %@, shiftModifiedCharacters: %@, markedCharacters: %@ \n"
- "keyCode: %#x, modifer: None, character: %@\n"
- "keyCode: %#x, modifer: Option+Shift, character: %@\n"
- "keyCode: %#x, modifer: Option, character: %@\n"
- "keyCode: %#x, modifer: Shift, character: %@\n"
- "launchRecapQueue"
- "modifier"
- "plist"
```
