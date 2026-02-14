# GoldenMorning社の1.5インチTFTモジュール 360×360 ST77916 GMT150-01M と ESP32-S3

<img src="./devboard.jpg" alt="drawing" width="300"/>

---

### 依存関係
- ESP IDF v5.5.2 (latest)
- espressif/esp_lcd_st77916 v1.0.1

---

### ハードウェア
- ESP32-S3
- 1.53 inch ST77916 Quad SPI

---

### PlatformIO (ESP32-S3-DevKitC-1)
このプロジェクトは、同梱の設定で PlatformIO からビルドできます。

1. PlatformIO をインストールした VS Code でフォルダを開く。
2. 環境 `esp32-s3-devkitc-1` を選択する。
3. ビルドと書き込み:

```sh
pio run -t upload
```

特定の ESP-IDF バージョンが必要な場合は、`platformio.ini` を更新してください。

このプロジェクトは、espressif のサンプル [spi_lcd_touch](https://github.com/espressif/esp-idf/tree/master/examples/peripherals/lcd/spi_lcd_touch)（タッチ機能なし）をベースに、1.53インチの ST77916 を Quad SPI モードで使用します。コンポーネントは [ESP LCD ST77916](https://components.espressif.com/components/espressif/esp_lcd_st77916/versions/1.0.1/readme) です。

使用したディスプレイは [GoldenMorning社の1.5インチTFTモジュール 360×360 ST77916 GMT150-01M](https://goldenmorninglcd.com/ja/TFT-%E3%83%87%E3%82%A3%E3%82%B9%E3%83%97%E3%83%AC%E3%82%A4-%E3%83%A2%E3%82%B8%E3%83%A5%E3%83%BC%E3%83%AB/1.5%E3%82%A4%E3%83%B3%E3%83%81-360x360-st77916-gmt150-01m/) のものです。

espressif のコンポーネント標準コードのままでは、ディスプレイは **動作しません**。この 1.53インチ版に必要な初期化コマンドが別途必要です。

[Arduino_GFX](https://github.com/moononournation/Arduino_GFX/blob/master/src/display/Arduino_ST77916.h#L51) の初期化コード `st77916_150_init_operations` を使うことで正常に動作しました。

---

### 配線
| Display    | ESP32 |
|------------|-------|
| GND        | GND   |
| VCC        | 5v or 3.3v    |
| SCL        | 18    |
| SDA (IO 0) | 9     |
| IO 1       | 10    |
| IO 2       | 11    |
| IO 3       | 12    |
| RST        | 4     |
| CS         | 5     |
| BL         | 17    |
| TE         | -     |

