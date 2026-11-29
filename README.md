# Cubebot
A Custom Desktop pet in the shape of a cube that moves around, can be petted, and makes noizes through its buzzers as well as emotions on its oled face. Cube bot can detect obstacles and desk edges.


## BOM

## Bill of Materials

| Component | Qty | Unit price (USD) | Line total (USD) |
|---|---:|---:|---:|
| [Seeed XIAO ESP32-C3](https://www.seeedstudio.com/Seeed-XIAO-ESP32C3-p-5431.html) | 1 | $4.99 | $4.99 |
| [N20 geared motor, 6 V, choose 60–110 RPM](https://www.aliexpress.com/item/1005004301243780.html) | 2 | ~$3.13 | ~$6.26 |
| [DRV8833 dual motor-driver module](https://www.aliexpress.com/item/1005006782141292.html) | 1 | ~$2.87 | ~$2.87 |
| [1.3-inch, 128×64 I²C OLED, SH1106](https://www.aliexpress.com/item/1005006099414855.html) | 1 | ~$3.61 | ~$3.61 |
| [TTP223 capacitive touch module](https://www.aliexpress.com/item/1005009931909538.html) | 1 | ~$2.54 | ~$2.54 |
| [VL53L0X distance sensor module](https://www.aliexpress.com/item/1005012456139246.html) | 1 | ~$1.09 | ~$1.09 |
| TCRT5000 downward-facing edge sensor modules | 4 | ~$0.65 | ~$2.60 |
| [Protected 3.7 V, 500 mAh LiPo battery](https://www.adafruit.com/product/1578) | 1 | $7.95 | $7.95 |
| [Small passive piezo buzzer](https://www.adafruit.com/product/1740) | 1 | $0.95 | $0.95 |
| N20-compatible wheels and motor brackets | 1 set | ~$6.00 | ~$6.00 |
| Small caster wheel | 1 | ~$1.50 | ~$1.50 |
| Power switch, wires, connectors, headers, and capacitors | 1 set | ~$5.00 | ~$5.00 |
| Simple enclosure (3D-printed) | 1 | $0–$5.00 | $0–$5.00 |
| Custom PCB fabrication | 1 | ~$5–$15 | ~$5–$15 |
| Estimated Total | 1 | N/A | $55.36 |

Total including estimated shipping and taxes: $85 (Upper most limit)

The battery is charged through the XIAO’s USB-C port when connected to its battery input. Check the exact XIAO board revision and battery wiring before ordering or powering it. Also check the motor’s stall current against the DRV8833 module rating, and confirm the sensor modules’ output voltage is safe for the XIAO’s 3.3 V GPIO.
