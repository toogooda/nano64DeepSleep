---
trigger: always_on
---

# Repo Rules: nano64DeepSleep (Tier 3)

Profile: shared_library
Default Branch: main

## Scope & Consumers
- **Purpose:** Centralized Watchdog Timer (WDT) `POWER_DOWN` / `IDLE` sleep cycles, wake interrupt management (`INT0`–`INT2` with `EIFR` clearing and debounce), and magnetic reed packaging toggle support.
- **Consumer Platforms (AVR ONLY):**
  - **ATmega644PA** sleeping field nodes (`LoraNodeButton`, `LoraNodeDualPIR`, `LoraNodeVictron`, `LoraNodeWaterTankLevel`).
  - Not used by ESP32 (`LoRaNetGateway`), STM32 (`STM32LoRaNode*`), or always-on AVR nodes (`LoraNodeDualGateController`, `LoraNodeRepeater`).

## Reliability Invariants
- Keep SRAM/Flash footprint minimal (ATmega644PA constraint) and never block or misconfigure the WDT.

## Self-Test
- Verify compilation (`pio run`) in at least one sleeping AVR consumer repo (e.g. `Nodes/LoraNodeButton` or `Nodes/LoraNodeDualPIR`) before pausing for Andrew's manual verification.
