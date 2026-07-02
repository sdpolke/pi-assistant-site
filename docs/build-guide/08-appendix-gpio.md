# Appendix: Quick Reference — GPIO Pins Used in This Guide

| Component | GPIO (BCM) | Physical Pin |
|---|---|---|
| LED (Phase 2) | GPIO17 | 11 |
| DHT22 data (Phase 4) | GPIO4 | 7 |
| PIR sensor out (Phase 4) | GPIO23 | 16 |
| Relay IN (Phase 5) | GPIO24 | 18 |
| Servo signal (Phase 5) | GPIO18 | 12 |

Always double check pinout against your specific board revision using `pinout` (run this command directly on the Pi after installing gpiozero — it prints an ASCII diagram of your GPIO header).
