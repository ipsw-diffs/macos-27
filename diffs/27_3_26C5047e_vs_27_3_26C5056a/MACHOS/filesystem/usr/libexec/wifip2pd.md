## wifip2pd

> `/usr/libexec/wifip2pd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__swift5_entry`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift5_mpenum`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__got`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`

```diff

-890.5.0.0.0
-  __TEXT.__text: 0x5ef144
-  __TEXT.__auth_stubs: 0x4f30
+890.7.0.0.0
+  __TEXT.__text: 0x5f2ed0
+  __TEXT.__auth_stubs: 0x4f80
   __TEXT.__objc_stubs: 0x4800
   __TEXT.__objc_methlist: 0x1c34
-  __TEXT.__const: 0x40a10
-  __TEXT.__cstring: 0xfb5a
-  __TEXT.__swift5_typeref: 0xd5dd
+  __TEXT.__const: 0x40a60
+  __TEXT.__cstring: 0xfb9a
+  __TEXT.__swift5_typeref: 0xd855
   __TEXT.__swift5_entry: 0x8
-  __TEXT.__oslogstring: 0x23b8c
-  __TEXT.__constg_swiftt: 0x106d8
-  __TEXT.__swift5_fieldmd: 0x16c14
-  __TEXT.__swift5_types: 0x130c
-  __TEXT.__swift5_builtin: 0x175c
-  __TEXT.__swift5_reflstr: 0x14f19
-  __TEXT.__swift5_assocty: 0x2d78
-  __TEXT.__swift5_proto: 0x3094
+  __TEXT.__oslogstring: 0x23cfc
+  __TEXT.__constg_swiftt: 0x106b8
+  __TEXT.__swift5_fieldmd: 0x16c2c
+  __TEXT.__swift5_types: 0x1308
+  __TEXT.__swift5_builtin: 0x1748
+  __TEXT.__swift5_reflstr: 0x14f59
+  __TEXT.__swift5_assocty: 0x2d60
+  __TEXT.__swift5_proto: 0x308c
   __TEXT.__objc_methtype: 0x2367
   __TEXT.__swift5_protos: 0x108
-  __TEXT.__swift5_capture: 0x85a4
-  __TEXT.__objc_methname: 0xa5c5
+  __TEXT.__swift5_capture: 0x864c
+  __TEXT.__objc_methname: 0xa605
   __TEXT.__objc_classname: 0x11f7
   __TEXT.__swift5_mpenum: 0x1b8
-  __TEXT.__swift_as_entry: 0x24c
-  __TEXT.__swift_as_ret: 0x1a0
-  __TEXT.__swift_as_cont: 0x67c
-  __TEXT.__unwind_info: 0x14c40
-  __TEXT.__eh_frame: 0x1f184
-  __DATA_CONST.__const: 0x3ace8
+  __TEXT.__swift_as_entry: 0x260
+  __TEXT.__swift_as_ret: 0x1b4
+  __TEXT.__swift_as_cont: 0x6a0
+  __TEXT.__unwind_info: 0x14d08
+  __TEXT.__eh_frame: 0x1f3bc
+  __DATA_CONST.__const: 0x3ae30
   __DATA_CONST.__cfstring: 0x20
   __DATA_CONST.__objc_classlist: 0x208
   __DATA_CONST.__objc_protolist: 0x2f0
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x178
-  __DATA_CONST.__auth_got: 0x27a0
+  __DATA_CONST.__auth_got: 0x27c8
   __DATA_CONST.__got: 0x1078
-  __DATA_CONST.__auth_ptr: 0x7a18
-  __DATA.__objc_const: 0xb168
+  __DATA_CONST.__auth_ptr: 0x7a70
+  __DATA.__objc_const: 0xb1a8
   __DATA.__objc_selrefs: 0x1700
   __DATA.__objc_data: 0x1a70
-  __DATA.__data: 0x15628
-  __DATA.__bss: 0x5e4d0
+  __DATA.__data: 0x15678
+  __DATA.__bss: 0x5e3d0
   __DATA.__common: 0xbe0
   - /System/Library/Frameworks/Combine.framework/Versions/A/Combine
   - /System/Library/Frameworks/CoreBluetooth.framework/Versions/A/CoreBluetooth

   - /usr/lib/swift/libswift_DarwinFoundation1.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 25349
-  Symbols:   2277
-  CStrings:  5635
+  Functions: 25392
+  Symbols:   2282
+  CStrings:  5644
 
Symbols:
+ _$sSh5unionyShyxGqd__n7ElementQyd__RszSTRd__lF
+ _$sSo17OS_dispatch_groupC8DispatchE6notify3qos5flags5queue7executeyAC0D3QoSV_AC0D13WorkItemFlagsVSo0a1_b1_H0CyyXBtF
+ _dispatch_group_create
+ _dispatch_group_enter
+ _dispatch_group_leave
CStrings:
+ ", datapathInitiators: "
+ ", datapathResponders: "
+ "94eb3161a841bdd8eb365fd0ddc9ffdd9dced01e53e2593587330a1975856350"
+ "Cannot defer the sleep acknowledgement, disabling NAN for sleep without waiting for datapaths to terminate"
+ "Datapaths terminated, disabling NAN for sleep"
+ "Timed out waiting for datapaths to terminate before sleep"
+ "Waiting for %ld datapaths to terminate before disabling NAN for sleep"
+ "WiFiP2P-890.7 Nov 17 2026 22:11:57"
+ "Woke before datapaths terminated for sleep, keeping NAN enabled"
+ "b700b4f4eae9502477304088ff4ca77f18e14daf8cdc3dc1a6d7705abe44294e"
+ "pendingSleepAcknowledgement"
+ "sleepDatapathTermination"
+ "{\n  \"WiFiAwareAllowedBundleIds\": {\n    \"dec63f56c13cdb7790de0cc63c9f2b4a71c43590ac7fff1b61b3c79f737cbaef\": {\n      \"WiFiAwareServices\": {\n        \"0031889daa080002484950db4ad3bf52519af97c835c772e5f36d2fac526a969\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"d9d4554f4c06247fe81113ef4c9f5990a1445183b7dbb1862212c30cfe95561b\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"64b8389ef92587260257d18244c072aac71381f0872b423aba1e3ee70ddfecfe\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"2bade6c580deaecb873804e4eec4714e639f1d8bb9f1765405f1ce77ca956640\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"b24b895d136d2cc89212ffb5c8942e626687d8a17dfe272fbd0416133828ca94\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"6723aab91ba4929b3fcb240bc571a9c494ba9ebfef64f80e451f98637f89b478\": {\n          \"Subscribable\": {},\n          \"Publishable\": {}\n        },\n        \"a1f8b915486074fbabeb1bc9872a0536ec13d244f8b72c6fbbe2eb202a77f35b\": {\n          \"Subscribable\": {},\n          \"Publishable\": {}\n        },\n        \"99cdf283bdea277361f8572995a32b6123fb63cd5bbb9cf93520bf2014b663f7\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"3da51da4c71254ea05b76494ea850b8149bbe5be994aad4ff2253d6e97badf61\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"8c3adeb09d059529954d4e4e6589af33561826f778c652fc37a70b5c0f18dcec\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        }\n      }\n    },\n    \"a2fc2c68892e4bf6d3c475258ff9a4c6bba705d9dbca4ef887f1cd4885434961\": {\n      \"WiFiAwareServices\": {\n        \"e4febc583d6f94b9d3066b08bf682d78d080784d2fe59dcb2b31e3f3b5464247\": {\n          \"Publishable\": {}\n        }\n      }\n    },\n    \"902efa5c8b56a74b4b9dc882f9f8ebe5e033ae775e95d1e599ca4fbb5c0653db\": {\n      \"WiFiAwareServices\": {\n        \"3ebc99cb8a8c4f0662ef40a6cd1aa856db98416877afe8744129c90465ab08c5\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        }\n      }\n    },\n    \"b72503d80f67bb1ff09de428ce25cf6c6d7aa6c67a1695caca6fb48e0a6f8a80\": {\n      \"WiFiAwareServices\": {\n        \"c378bea16155ff79c98d19b1efe41b65904ab2acd7a692c0015f196eb0b8fafc\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"661f8d2d7ea9d9b11ed75a08b29e9310532ebf55377bd5208e26cffd19fe052d\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        }\n      }\n    },\n    \"dd8423e8614207d3d51dc26d753dde5e818567eead3375bd6f49aa7554bade14\": {\n      \"WiFiAwareServices\": {\n        \"e4febc583d6f94b9d3066b08bf682d78d080784d2fe59dcb2b31e3f3b5464247\": {\n          \"Subscribable\": {}\n        }\n      }\n    },\n    \"4d42f8845efd57c1a9387e65b2dcd5d1a5bcdd7ce819af5b7ce8160838492128\": {\n      \"WiFiAwareServices\": {\n        \"3ebc99cb8a8c4f0662ef40a6cd1aa856db98416877afe8744129c90465ab08c5\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        }\n      }\n    }\n  }\n}"
+ "{\n  \"e5132503f8b062d05ec8a73684b01bd5c2166ba42b702ea904b1030a17f4e415\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"iOS\"\n      ],\n      \"ClientID\": [\n        \"ASKAdvertiser\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    }\n  },\n  \"558d3d0de0b89da2521f49dd5b5cbeff2f4044ab13d2b9a1bb54d41fa9f7d50e\": {\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    },\n    \"NoConsoleUser\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    }\n  },\n  \"900cbc56332d618b0222c98f47445e116f611d06512ad500a9be5e9582b80a1c\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"macOS\"\n      ],\n      \"ClientID\": [\n        \"Airplay\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"macOS\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"macOS\"\n      ]\n    }\n  },\n  \"25e9711d8b75db463d447ad47438b9a855aa1822b0f3fe9647dd49144fd7a8c0\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"iOS\"\n      ],\n      \"ClientID\": [\n        \"ASK\",\n        \"DDUI\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    }\n  },\n  \"fdc55a11b5873e0a774e6d77d505ec56251063035fb00c56228a4a7bc734093a\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"tvOS\"\n      ],\n      \"ClientID\": [\n        \"Airplay\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"tvOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Timeout\": 120,\n      \"Platforms\": [\n        \"iOS\",\n        \"tvOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"tvOS\"\n      ]\n    }\n  },\n  \"9e229407bf8fbc6aee726c3161743f69a149cf2f0203af666049840c24fdb21d\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"iOS\"\n      ],\n      \"ClientID\": [\n        \"MARS\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    }\n  },\n  \"47a6f533c77acd4b094035ed1eb94d4222decda25fd349ee7ef3093af459e9c6\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\",\n        \"tvOS\",\n        \"visionOS\"\n      ],\n      \"ClientID\": [\n        \"CLI\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\",\n        \"tvOS\",\n        \"visionOS\",\n        \"watchOS\"\n      ]\n    },\n    \"TDS\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\",\n        \"tvOS\",\n        \"visionOS\",\n        \"watchOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\",\n        \"tvOS\",\n        \"visionOS\",\n        \"watchOS\"\n      ]\n    }\n  },\n  \"40cea939926a73481d6f8c4bf00f2e4a0835447052606ceb7275b4f122b81c92\": {\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"visionOS\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"visionOS\"\n      ]\n    }\n  },\n  \"eec201ba38cd04dc3e8917f0b7dfa05db61d5832025575d2a56f76a6dc898772\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ],\n      \"ClientID\": [\n        \"Airplay\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ],\n      \"Timeout\": 120\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ]\n    }\n  },\n  \"46a3ad9b7d6a0f24378f620718d6bb7b2a9f37696c40c06de7ac509783b8ebee\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ],\n      \"ClientID\": [\n        \"Terminus\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ]\n    }\n  },\n  \"c05bd846d9e25f8ac4aaaaf542956622979ccba2abc267a54627f0bdf2796b3f\": {\n    \"Publish\": {\n      \"Platforms\": [\n        \"macOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"macOS\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"macOS\"\n      ]\n    }\n  },\n  \"cf40ce1cefbdb7d8c637205f0f1278d462d0c9a99fcb9c5f11a1ce271a112f56\": {\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    },\n    \"NoConsoleUser\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    }\n  },\n  \"15a2f05ae659d78048c15990b7444ac49c7d1ee780de5c02bd7acbe9841ebc07\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"iOS\"\n      ],\n      \"ClientID\": [\n        \"Migration\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    }\n  }\n}"
- "5847298215aa4c496349d419114565ede536b076e8e34688ef2504fdaf52519b"
- "9105287f0003abe9b7d3272855d4b43cf4b3f61d59126dcf009b20dc0b8e53f5"
- "WiFiP2P-890.5 Nov 10 2026 02:11:40"
- "{\n  \"WiFiAwareAllowedBundleIds\": {\n    \"33edcace6e42e7bf0a6fd73d3b209a2b496f98b5e1f3ecc1f96a079dbedd1583\": {\n      \"WiFiAwareServices\": {\n        \"2c785e3dee84cac7486b77412356f77571ccf334864b4992c417254a1ab29944\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"a8cd6b783fd23557b60fe766b6a8ad15098bb98713e57b8168e1edb069f8ad07\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"e78efbf254ee0c26b695cc2c7bb531dca3c8b86b9b669df2ca0f05bcd0019c82\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"886162ceaf3ffb2aeb21878649c8ad6976506f8da0852521f72796c2a29ff083\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"fb596edf042d7ded66d1d83a28d6f4dd3021336de2670d9211fe805c469fb61f\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"a916d4a926cb860bf4dc7147cee2779b0901db26a2be56eae994f37135c8594b\": {\n          \"Subscribable\": {},\n          \"Publishable\": {}\n        },\n        \"f5a0259fae4d0916e2f195129a6bbf4946a4892f047d87b55b062e672bad9c1e\": {\n          \"Subscribable\": {},\n          \"Publishable\": {}\n        },\n        \"6238544d0a4be0074335b953f3b3d5e3c418e54ddb8ba444ded7f6db1e597747\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"9b689859e0712e72565c533dbf99e41bef513499d482683eea5418fd6faab66e\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"09835287ab4a0f9b229a7c5ccc0d02b6a33823309750ea2188e3236993d235ed\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        }\n      }\n    },\n    \"c63d9cd0eae133f02d92a5d981fba74e74ed058de8cb4f92062e577c1ce26bde\": {\n      \"WiFiAwareServices\": {\n        \"8db85fc009a971ad299be822b388fc3773421b941c2f4a97b350ba358562bb11\": {\n          \"Publishable\": {}\n        }\n      }\n    },\n    \"07e72018e8147a4dd82a8b5b6c936fca05a34a6add805f3da8143c7a89841c5a\": {\n      \"WiFiAwareServices\": {\n        \"183e78bcee1a86c6e5b70840285317815204a34c508ac41760c3bf9780b7010a\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        }\n      }\n    },\n    \"fa0cc9e4da64c9c764a24d93b20cbec3dadbe187b88ce9904b30311a81378f18\": {\n      \"WiFiAwareServices\": {\n        \"686a47790c2eaccfb020862b23f33d54d166dc31c2c4e9aa93f252522e8eaa76\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"5095a77b7edf534f9bf65389fe984ff76672425785f4a1250fa6c714a70561d8\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        }\n      }\n    },\n    \"c68588635ff839ed273178024ff9556ded919a17dc157c3b575a8a0cfe77fc0d\": {\n      \"WiFiAwareServices\": {\n        \"8db85fc009a971ad299be822b388fc3773421b941c2f4a97b350ba358562bb11\": {\n          \"Subscribable\": {}\n        }\n      }\n    },\n    \"adf4329264c0a5404f8eff0c7a7bdaedb94f859e5edf599346874d2127f4478e\": {\n      \"WiFiAwareServices\": {\n        \"183e78bcee1a86c6e5b70840285317815204a34c508ac41760c3bf9780b7010a\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        }\n      }\n    }\n  }\n}"
- "{\n  \"c281f50e31f64afb3d059bc41a209eddf46153634ed44242cf76189a7da52875\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"iOS\"\n      ],\n      \"ClientID\": [\n        \"ASKAdvertiser\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    }\n  },\n  \"546f1618aaac85710cfe0b8bda6c703194125a3436d262f1f1a1ac4a62924728\": {\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    },\n    \"NoConsoleUser\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    }\n  },\n  \"0ba069d287264992c53363abb93847b511d47240582da1d5474f327e8200d9a0\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"macOS\"\n      ],\n      \"ClientID\": [\n        \"Airplay\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"macOS\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"macOS\"\n      ]\n    }\n  },\n  \"8a5facd7fb20422102ade60be6c72497338b14b690b385308261f72b086ae1e4\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"iOS\"\n      ],\n      \"ClientID\": [\n        \"ASK\",\n        \"DDUI\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    }\n  },\n  \"05c9b2e6ed59b8f06a21c0cba0bc94a9042a03947faf00e6d7cf1e5e6cd92e30\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"tvOS\"\n      ],\n      \"ClientID\": [\n        \"Airplay\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"tvOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Timeout\": 120,\n      \"Platforms\": [\n        \"iOS\",\n        \"tvOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"tvOS\"\n      ]\n    }\n  },\n  \"bdc065138de99c418b0a7bb030addb625174d89bd5cb2e62660cd37c63ff2709\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"iOS\"\n      ],\n      \"ClientID\": [\n        \"MARS\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    }\n  },\n  \"150fd0a734a9192d08ab559af5b5707e85d770dda287a249ca427183856ef447\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\",\n        \"tvOS\",\n        \"visionOS\"\n      ],\n      \"ClientID\": [\n        \"CLI\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\",\n        \"tvOS\",\n        \"visionOS\",\n        \"watchOS\"\n      ]\n    },\n    \"TDS\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\",\n        \"tvOS\",\n        \"visionOS\",\n        \"watchOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\",\n        \"tvOS\",\n        \"visionOS\",\n        \"watchOS\"\n      ]\n    }\n  },\n  \"ac593b852d1fe13bb8c5182c7a7a155676ee04061a4fac2cf36902c080ef4e66\": {\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"visionOS\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"visionOS\"\n      ]\n    }\n  },\n  \"805c287e6b9470e1143d14f312fd612c20fca1a219f1a4b09b1f9f1308d8903d\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ],\n      \"ClientID\": [\n        \"Airplay\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ],\n      \"Timeout\": 120\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ]\n    }\n  },\n  \"9f6e03746168a17a3ce8805bc545c26b52b7032ad3bf70d2e3e7ee9d99517e34\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ],\n      \"ClientID\": [\n        \"Terminus\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ]\n    }\n  },\n  \"15dac950112b2ca98f28f2d2389de3a87696c55cc283f7766d8e6e897a18ae6d\": {\n    \"Publish\": {\n      \"Platforms\": [\n        \"macOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"macOS\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"macOS\"\n      ]\n    }\n  },\n  \"4cc1dde21a0c38ca9dd728b26c559c02ddc8210ebe002437c309034cfe77bab1\": {\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    },\n    \"NoConsoleUser\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    }\n  },\n  \"2005e83bb2216ca80980532f4a68a0036ec43946d4cdebe4b15d900019c224fc\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"iOS\"\n      ],\n      \"ClientID\": [\n        \"Migration\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    }\n  }\n}"
```
