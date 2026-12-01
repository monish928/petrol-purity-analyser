# petrol-purity-analyser
PetroCheck is a low-cost, battery-powered handheld analyzer that estimates petrol purity from a 25 ml sample in about two seconds. Two independent sensors feed an ESP32: an AC-driven conductivity probe (NE555 at ~4.8 kHz, which avoids electrolysis) and a capacitive plate pair that acts as the timing capacitor of a second NE555 oscillator. A DS18B20 probe supplies temperature correction, and a weighted score (55% capacitive, 35% conductivity) is shown as purity %, PASS/CHECK/FAIL, and the suspected adulterant on a 0.96" OLED. An RGB LED and buzzer give a result without reading the screen.

Scope: Water detection is the primary, literature-backed capability. Kerosene discrimination is limited by the capacitive sensor's resolution, and the FDC1004 capacitance-to-digital IC is documented as the planned upgrade.

Hardware: ESP32-WROOM-32 (30-pin), 18650 + TP4056 + MT3608 power chain, a custom EasyEDA PCB, and a 3D-printed PETG sensing chamber and enclosure.
