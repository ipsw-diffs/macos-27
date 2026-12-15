## com.apple.driver.AppleSEPManager

> `com.apple.driver.AppleSEPManager`

```diff

-928.60.5.0.0
-  __TEXT.__cstring: 0xd49d
+928.80.2.0.0
+  __TEXT.__cstring: 0xd5c9
   __TEXT.__const: 0x56c
-  __TEXT_EXEC.__text: 0x2f0ec
+  __TEXT_EXEC.__text: 0x2f1e8
   __TEXT_EXEC.__auth_stubs: 0x920
   __DATA.__data: 0x168
   __DATA.__common: 0xb08

   __DATA_CONST.__auth_got: 0x490
   __DATA_CONST.__got: 0x138
   __DATA_CONST.__auth_ptr: 0x8
-  Functions: 1779
+  Functions: 1780
   Symbols:   1891
-  CStrings:  1172
+  CStrings:  1175
 
Symbols:
+ __ZN12AppleSEPXART25fetch_xart_known_sessionsEhPvPm
+ ____ZN12AppleSEPXART25fetch_xart_known_sessionsEhPvPm_block_invoke
- __ZN12AppleSEPXART25fetch_xart_known_sessionsEhPv
- ____ZN12AppleSEPXART25fetch_xart_known_sessionsEhPv_block_invoke
Functions:
+ ____ZN12AppleSEPXART25fetch_xart_known_sessionsEhPvPm_block_invoke
- __ZN12AppleSEPXART9MetaClassC1Ev
~ __ZN12AppleSEPXART9_xmsgSendEPNS_11XARTMessageEPNS_18xart_buffer_configEj : 372 -> 392
~ __ZN12AppleSEPXART15_xmsgSendLockedEPNS_11XARTMessageEPNS_18xart_buffer_configEPj : 1144 -> 1176
+ __ZN18AppleSEPUserClient36DispatchUserClientFetchKnownSessionsEPS_PvP25IOExternalMethodArguments
~ __ZN18AppleSEPUserClient29DispatchUserClientLynxGetCPSNEPS_PvP25IOExternalMethodArguments : 424 -> 420
~ __ZN18AppleSEPUserClient31DispatchUserClientLynxGetPubKeyEPS_PvP25IOExternalMethodArguments : 416 -> 412
~ __ZN18AppleSEPUserClient32DispatchUserClientLynxGetAppHashEPS_PvP25IOExternalMethodArguments : 332 -> 328
~ _OUTLINED_FUNCTION_5 : 16 -> 12
~ _OUTLINED_FUNCTION_6 : 12 -> 24
- _OUTLINED_FUNCTION_7
+ __ZN12AppleSEPXART15_initOOLBuffersEv.cold.3
~ __ZN18AppleSEPUserClient24DispatchUserClientGetLogEPS_PvP25IOExternalMethodArguments : 300 -> 312
- __ZN18AppleSEPUserClient36DispatchUserClientFetchKnownSessionsEPS_PvP25IOExternalMethodArguments
~ __ZN18AppleSEPUserClient26DispatchUserClientProcInfoEPS_PvP25IOExternalMethodArguments : 268 -> 280
+ __ZN18AppleSEPUserClient31DispatchUserClientLynxGetPubKeyEPS_PvP25IOExternalMethodArguments.cold.2
CStrings:
+ "!buffer_config_p->receive_OOL_data_p || buffer_config_p->receive_OOL_bytes_p"
+ "AppleSEP:WARNING: received OOL data of length %d but receive buffer only accommodates %zu\n"
+ "static IOReturn AppleSEPUserClient::DispatchUserClientFetchKnownSessions(AppleSEPUserClient *, void *, IOExternalMethodArguments *)"
```
