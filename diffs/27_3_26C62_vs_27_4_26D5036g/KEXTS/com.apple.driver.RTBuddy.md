## com.apple.driver.RTBuddy

> `com.apple.driver.RTBuddy`

```diff

-778.60.5.0.0
-  __TEXT.__cstring: 0xaa2c
-  __TEXT.__os_log: 0xe93
+778.80.2.0.0
+  __TEXT.__cstring: 0xaab7
+  __TEXT.__os_log: 0xef8
   __TEXT.__const: 0x288
-  __TEXT_EXEC.__text: 0x4770c
-  __TEXT_EXEC.__auth_stubs: 0xb40
+  __TEXT_EXEC.__text: 0x47a40
+  __TEXT_EXEC.__auth_stubs: 0xb50
   __DATA.__data: 0x128
   __DATA.__common: 0xb98
   __DATA_CONST.__mod_init_func: 0x140
   __DATA_CONST.__mod_term_func: 0x140
   __DATA_CONST.__const: 0x14520
   __DATA_CONST.__kalloc_type: 0x1380
-  __DATA_CONST.__assert: 0x1a4
+  __DATA_CONST.__assert: 0x1cc
   __DATA_CONST.__kalloc_var: 0xf0
-  __DATA_CONST.__auth_got: 0x5a0
+  __DATA_CONST.__auth_got: 0x5a8
   __DATA_CONST.__got: 0x188
-  Functions: 2458
-  Symbols:   3242
-  CStrings:  1169
+  Functions: 2461
+  Symbols:   3247
+  CStrings:  1174
 
Symbols:
+ __ZN16MetricDimensions15appendDimensionEhPKvmhS1_m
+ __ZZL21parseMetricDimensionsPK19RTK_metric_metadataPKhS3_hP8os_log_sR16MetricDimensionsE11_os_log_fmt
+ __ZZN16MetricDimensions15appendDimensionEhPKvmhS1_mE6__desc
+ __ZZN16MetricDimensions15appendDimensionEhPKvmhS1_mE6__desc_0
+ _kfree_data
CStrings:
+ "%u"
+ "2 * sizeof(_os_metric_label_hdr_s) + key_length + value_length <= (size_t)(buffer + sizeof(buffer) - blob)"
+ "23:09:35"
+ "Dec  4 2026"
+ "RTBuddy: metric dimension dropped: source %u label_offset 0x%x dimension %u: invalid code value 0x%x"
+ "count < kMaxDimensions"
+ "index"
- "17:43:04"
- "Nov 14 2026"
```
