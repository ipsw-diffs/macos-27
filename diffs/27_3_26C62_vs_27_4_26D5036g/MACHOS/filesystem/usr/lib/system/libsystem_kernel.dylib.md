## libsystem_kernel.dylib

> `/usr/lib/system/libsystem_kernel.dylib`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__AUTH_CONST.__const`
- `__DATA.__data`
- `__DATA_DIRTY.__data`

```diff

-13432.61.2.0.0
-  __TEXT.__text: 0x3516c
+13432.80.42.0.0
+  __TEXT.__text: 0x35194
   __TEXT.__const: 0xcd8
   __TEXT.__cstring: 0x6a03
   __TEXT.__unwind_info: 0x15c0

   __DATA_DIRTY.__data: 0x18
   __DATA_DIRTY.__bss: 0x40
   __DATA_DIRTY.__common: 0x690
-  Functions: 1571
-  Symbols:   1748
+  Functions: 1573
+  Symbols:   1750
   CStrings:  995
 
Symbols:
+ _work_interval_instance_get_cpu_deadline
+ _work_interval_instance_set_cpu_deadline
Functions:
~ _work_interval_instance_clear : 20 -> 24
+ _work_interval_instance_set_complexity
+ _work_interval_instance_get_complexity
~ _work_interval_instance_finish : 128 -> 132
```
