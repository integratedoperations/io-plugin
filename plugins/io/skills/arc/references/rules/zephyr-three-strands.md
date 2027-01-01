---
kind: rule
status: accepted
source: interrogator/docs/ZEPHYR.md
---

Three strands share the Zephyr name. Do not treat them as one network.

The production overlay is `zephyr-cloud` and `zephyr-native-client`. Guards use classical TLS. Clients use hybrid `X25519MLKEM768`. The membership network is `zephyr-node` and `zephyr-guard`, and it is the long-term architecture, not the overlay path. The in-app overlay (`apps/zephyr_client`, `apps/zephyr_desktop`, and the tunnel) is frozen and retiring. "Session namespaces", "WebSocket through the loopback proxy", and "TLS passthrough" describe that retiring code.

As of the 2026-10-27 table in that doc, `zephyr-node` is not deployed anywhere and `zephyr-guard` runs only in QEMU. Those two sentences are a snapshot, not a claim that the table is still current.
