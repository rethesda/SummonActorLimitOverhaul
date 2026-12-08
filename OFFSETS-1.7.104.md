# Conjuration Limit Fix: offsets for Skyrim 1.7.104

Every address, vtable slot and hardcoded class offset in plugin.cpp. The offsets count from the start of the function with that Address Library ID. The last column is blank to fill in.

## Call hooks

Each must land on a 5-byte call.

| Hook | 1.5.97 | 1.6.1170 | Source | 1.7.104 |
|---|---|---|---|---|
| CommandedActorLimitHook | `38993 + 0xA1` | `40056 + 0xEC` | [plugin.cpp:296](src/plugin.cpp#L296) | |
| CommandedActorHook | `38904 + 0x14B` | `39950 + 0x12B` | [plugin.cpp:300](src/plugin.cpp#L300) | |
