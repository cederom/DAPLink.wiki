| VENDOR | BOARD | ID | RESET | STATUS |
| --- | --- | --- | --- | --- |
| Freescale | `{K,KL,kW}*` | `*` | HARDWARE + BEFORE_INIT + QUIRK + (UN)LOCK + SECURITY_BITS <- TODO CLEAN? |
| Nordic | `{*}` | `*` | SOFTWARE + QUIRK <- TODO CLEAN? |
| NXP | 'LPC*` | `*` | HARDWARE |
| NXP | LPC4088 | `*` | QUIRK <- TODO CLEAN |
| Onsemi | NCS6510 | `*` | SOFTWARE <- TODO MAKE GENERIC? |
| Renesas | RZA1H | `*` | HARDWARE |
| SiliconLabs | `*` | `*` | SOFTWARE |
| STM | `*` | `*` | HARDWARE |
| STM | NZ32SC151 | `*` | HARDWARE |
| STM | xDOT-L151 | `*` | HARDWARE |
| Toshiba | `*` | `*` | SOFTWATE + HARDWARE_PRE_INIT | :red_circle: UNAVAILABLE |
| Wiznet | `*` | `*` | QUIRK <- TODO MIXED TO BE CLEANED OUT | :red_circle: UNAVAILABLE |

Full board list with ID: https://github.com/ARMmbed/DAPLink/blob/master/test/info.py