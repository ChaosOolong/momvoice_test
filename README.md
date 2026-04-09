# Techical Guidance for MOMVOICE Hareware Development

The main chip of MOMVOICE hardware is **ESP32-S3-WROOM-1** produced by ESPRESSIF. For further development of functions such as Bluetooth streaming and local SD card playback, there are some recommendations as follow:

### A. ESP-IDF + ESP-ADF
Using **ESP-IDF**([ESP-IDF Programming Guide](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/index.html)) as the base, integrated with **ESP-ADF**([GitHub - espressif/esp-adf: Espressif Advanced Development Framework for Multimedia Applications](https://github.com/espressif/esp-adf)) is recommended.

**IDE:** Visual Studio/VS Code with ESP-IDF Extension
**Compiler:** GNU Toolchain for ESP32-S3
**Framework:
- **ESP-IDF (v5.0 or later):** For low-level peripheral management (GPIO, SDMMC, I2S).
- **ESP-ADF:** Specifically designed for audio logic, providing pre-built pipelines for SBC/AAC decoding and MP3/WAV local playback.


### B. ESP32-A2DP + AudioI2S
A simpler approach if the you prefers an **Arduino-based environment**([Getting Started with ESP32 Arduino · Developer Portal](https://developer.espressif.com/blog/2025/10/arduino-get-started/)).
- **Mechanism:** Utilize the **`ESP32-A2DP` library** ([Bluetooth® A2DP API - ESP32 - — ESP-IDF Programming Guide v5.5.2 documentation](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/api-reference/bluetooth/esp_a2dp.html)) for A2DP Sink functionality and the `ESP32-audioI2S` library for FATFS-based SD card reading.
- **Pros:** Faster initial setup and a large community for troubleshooting.
- **Cons:** Higher CPU overhead and less flexibility in mixing or cross-fading audio sources.

