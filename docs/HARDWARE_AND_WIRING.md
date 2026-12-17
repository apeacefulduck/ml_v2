# Donanım, Pin Eşlemesi ve Bağlantı Doğrulama Rehberi

**Son Güncelleme:** 17 Aralık 2026  
**Güncel Sistem Şeması:** [system_block_diagram.svg](system_block_diagram.svg)

Bu belge, projedeki kaynak kodlardan (`firmware/esp32_s3/test.jetson.ino`, `firmware/esp32_s3/calisankod.ino`) doğrudan doğrulanmış pin eşlemelerini, güvenlik katmanı farklarını, parça listesini ve araç üzerinde fiziksel olarak doğrulanması gereken (`doğrulanmalı`) bağlantıları içerir.

---

## 1. Doğrulanmış ESP32-S3 Pin Tablosu

Aşağıdaki pinler hem `test.jetson.ino` hem de `calisankod.ino` içinde bire bir aynıdır.

### 1.1 Motor Sürücü (L298N Çift H-Köprü)

| L298N Pini | ESP32-S3 GPIO | `test.jetson.ino` Kanalı | `calisankod.ino` Fonksiyonu | İleri (`hiz > 0`) Polaritesi | Geri (`hiz < 0`) Polaritesi |
|---|---|---|---|---|---|
| `ENA` | `GPIO 15` | Kanal A (fiziksel **SOL**) | `sagMotor()` | `analogWrite(abs(hiz))` | `analogWrite(abs(hiz))` |
| `IN1` | `GPIO 4` | Kanal A (fiziksel **SOL**) | `sagMotor()` | `LOW` | `HIGH` |
| `IN2` | `GPIO 5` | Kanal A (fiziksel **SOL**) | `sagMotor()` | `HIGH` | `LOW` |
| `ENB` | `GPIO 16` | Kanal B (fiziksel **SAĞ**) | `solMotor()` | `analogWrite(abs(hiz))` | `analogWrite(abs(hiz))` |
| `IN3` | `GPIO 6` | Kanal B (fiziksel **SAĞ**) | `solMotor()` | `HIGH` | `LOW` |
| `IN4` | `GPIO 7` | Kanal B (fiziksel **SAĞ**) | `solMotor()` | `LOW` | `HIGH` |

> **Önemli Adlandırma Notu:** `calisankod.ino` içinde `A` (sola dönüş) komutu `solMotor(hiz)` ve `sagMotor(0)` çağırdığı için, `test.jetson.ino` yorumunda `ENA/IN1/IN2` (Kanal A) fiziksel **SOL** teker grubu, `ENB/IN3/IN4` (Kanal B) fiziksel **SAĞ** teker grubu olarak eşlenmiştir. `AGENT_OTONOM_RC_ARAC_PROJE_BAGLAMI.md` §4.1 ise `OUT1/OUT2`'yi sağ, `OUT3/OUT4`'ü sol olarak yazar. Bu farkın tekerlekler havadayken fiziksel olarak doğrulanması gerekir.

### 1.2 Mesafe Sensörü (VL53L0X ToF — I²C)

| VL53L0X Pini | ESP32-S3 GPIO | Not |
|---|---|---|
| `SDA` | `GPIO 17` | I²C veri hattı (`100 kHz`, adres `0x29`) |
| `SCL` | `GPIO 18` | I²C saat hattı (`100 kHz`) |
| `VIN` | `3.3V` | **Doğrulanmalı** (`3.3V` vs `5V` breakout regülatörü) |
| `GND` | `GND` | Ortak GND |
| `XSHUT` / `GPIO1` | Bağlı değil | **Doğrulanmalı** (kodda kullanılmıyor) |

- **Kütüphane:** **Pololu `VL53L0X.h`** (eski notlarda geçen Adafruit kütüphanesi değil).
- **Mod:** Long Range (`signalRateLimit = 0.1`, `PreRange = 18`, `FinalRange = 14`, `timingBudget = 50000 µs`).

### 1.3 Seri Haberleşme (Jetson ↔ ESP32-S3)

- **Arayüz:** USB Seri (`115200 baud`, `8N1`).
- **Komut Protokolü (`test.jetson.ino`):**
  - `M,<sol>,<sag>\n` — Diferansiyel PWM (`-255` .. `255`).
  - `W` / `S` / `A` / `D` — Tek karakterli manuel test (`A`/`D` iç tekeri `NORMAL_HIZ * 0.35` olarak ayarlar).
  - `X` — Acil duruş (tüm PWM'ler `0`, tüm `IN` pinleri `LOW`).

---

## 2. Güvenlik Katmanı Karşılaştırması: `calisankod.ino` vs `test.jetson.ino`

| Özellik | `calisankod.ino` (Eski Manuel Test) | `test.jetson.ino` (Jetson Entegrasyon) |
|---|---|---|
| **Komut Watchdog (`KOMUT_TIMEOUT_MS`)** | **Yok** (bağlantı kesilirse son komut sürer) | **500 ms** (timeout'ta `dur()`) |
| **Acil Durma Mesafesi (`DURMA_MESAFESI`)** | `≤ 20.0 cm` | `≤ 20.0 cm` |
| **Yavaşlama Bölgesi (`30/35 cm`)** | `≤ 30.0 cm` → `YAVAS_HIZ = 65` | **Yok** (`mesafeyeGoreOlcekle()` doğrudan `pwm` döner) |
| **Sensör Veri Yaşı (`MAX_VERI_YASI`)** | `400 ms` | `400 ms` |
| **`> 2000 mm` Okuma (örn. `8190 mm`)** | **Geçersiz** kabul eder ve aracı durdurur | **Açık yol** kabul eder (`250.0 cm` olarak işler) |
| **`< 20 mm` veya I²C Timeout** | Geçersiz → duruş | Geçersiz → duruş |
| **Ölçüm / Yazdırma Aralığı** | `100 ms` / `500 ms` | `100 ms` / `500 ms` |
| **Varsayılan `NORMAL_HIZ`** | `100` | `75` (`KALKIS_HIZ = 75`, `KALKIS_SURE_MS = 65 ms`) |
| **Protokol** | Yalnızca `W/S/A/D/X` | `M,sol,sag` + `W/S/A/D/X` |

> **Not:** `test.jetson.ino` içinde VL53L0X `sensor.init()` başarısız olursa motorlar kapalı bırakılır ve sonsuz bekleme döngüsüne girilir. Ayrıca 500 ms watchdog süresi, sensör okuma ve döngü bloklamaları nedeniyle kesin donanımsal üst sınır değildir; bağımsız güç kesme erişimi her zaman hazır tutulmalıdır.

---

## 3. Parça Listesi (BOM) ve Eski Tekliften Farklar

| Bileşen | Güncel Kullanılan | İlk Teklif / Eski Repo | Değişiklik Notu |
|---|---|---|---|
| **Ana Bilgisayar** | NVIDIA Jetson Orin Nano Super | Aynı | Web UI + Wi-Fi erişimi Jetson üzerinde (`rc-web.service`) |
| **Mikrodenetleyici** | ESP32-S3 N16R8 | ESP32 | Yerel engel güvenliği ve L298N PWM sürücü |
| **Kamera** | **A4Tech PK-925H** (USB, `1280×720 @ 30 FPS`) | IMX219 (CSI) | USB tak-çalıştır ve montaj kolaylığı |
| **Mesafe Sensörü** | **VL53L0X** (I²C ToF, Pololu kütüphanesi) | HC-SR04 (ultrasonik) | Eski notlarda Adafruit kütüphanesi geçse de kodda Pololu `VL53L0X.h` kullanılır |
| **Motor Sürücü** | L298N Çift H-Köprü | Aynı | 4 adet TT DC redüktörlü motor (sol 2×, sağ 2× paralel) |
| **Güç Sistemi** | *Doğrulanmalı* (aşağıdaki checklist) | 4S LiPo + 400W Boost (19V) + 6V buck | 30 Kasım bağlam notunda `3S 5200 mAh LiPo + XL4016 (7.5V) + MP1584 (5V)` geçer |

---

## 4. Arşivlenen vs Güncel Şemalar

- **Güncel (17 Aralık 2026):** `docs/system_block_diagram.svg` — Wi-Fi erişiminin ESP32'de değil **Jetson Orin Nano Super** üzerinde olduğunu, 3 sıfırdan CNN modelini (`LaneCNN`, `SignCNN STOP v2`, `SignCNN Crosswalk v2`), `PyTorch CUDA FP32` (`--use-trt` opsiyonel) ve güç belirsizliğini doğru şekilde gösterir.
- **Arşiv (`docs/archive/`):**
  - `system_block_diagram_20261014.png` ve `ML_block_diagram_0_20261014.drawio` (14 Ekim 2026 ilk sürüm — `4S LiPo`, `19V` boost, `6V` buck referansı).
  - `system_block_diagram_20261129.svg` (29 Kasım 2026 sürümü — **eski:** Wi-Fi bağlantısını ESP32-S3 üzerinde gösteriyordu).
  - `README_old_20261014.md` ve `README_old_20261130.md` (önceki repo README sürümleri).

---

## 5. Fiziksel Olarak Doğrulanması Gereken Bağlantılar (`doğrulanmalı`)

Aşağıdaki maddeler yalnızca kod incelemesiyle kesinleştirilemez; araç üzerinde fiziksel ölçüm/kontrol gerektirir:

- [ ] **Batarya ve Motor Besleme Gerilimi:** Araçta eski şemadaki `4S LiPo (14.8V) + 400W Boost (19V) + 6V buck` mı, yoksa bağlam notundaki `3S 5200 mAh LiPo (11.1V) + XL4016 (7.5V motor) + MP1584 (5V lojik)` mi takılı? Jetson'un `19V` boost beslemesi, ana sigorta, ana kesici anahtar ve LVC (düşük gerilim kesici) durumunu teyit et.
- [ ] **Ortak GND:** LiPo, DC-DC dönüştürücüler, Jetson, ESP32-S3, L298N ve VL53L0X arasında ortak toprak (`GND`) bağlantısını multimetre ile doğrula.
- [ ] **MP1584 5V Yükte Gerilim Düşümü ve Backfeed:** Bağlam notunda MP1584 çıkışının yüksüz `5.0V`, yüklü `4.7V` olduğu bildirilmiştir. ESP32-S3 aynı anda hem USB (Jetson) hem harici 5V ile besleniyorsa ters akım (backfeed) korumasını doğrula.
- [ ] **L298N `OUT1/OUT2` ve `OUT3/OUT4` Fiziksel Eşlemesi:** Tekerlekler havadayken `M,80,0` (yalnızca sol) ve `M,0,80` (yalnızca sağ) göndererek hangi fiziksel tekerlek grubunun hangi yönde döndüğünü teyit et (`AGENT_OTONOM_RC_ARAC_PROJE_BAGLAMI.md` §4.1 ile `test.jetson.ino` arasındaki sağ/sol adlandırma farkını kapat).
- [ ] **L298N Jumper Durumları:** `ENA`, `ENB` ve `5V-EN` jumper'larının çıkarılmış olduğunu fiziksel olarak kontrol et.
- [ ] **VL53L0X Besleme ve Kontrol Pinleri:** Breakout kartının `VIN` pininin `3.3V` mi `5V` mi bağlandığını, `XSHUT` ve `GPIO1` pinlerinin boşta olduğunu teyit et.
- [ ] **ESP32-S3'te Yüklü Firmware:** Kartta gerçekten `test.jetson.ino` mu (`500 ms` watchdog'lu), yoksa `calisankod.ino` mu yüklü olduğunu açılış seri mesajı ve USB bağlantısı kesme testiyle (tekerlekler havada) doğrula.
- [ ] **Jetson Aktif `systemd` Drop-in Yapılandırması:** Depodaki `runtime/jetson/systemd/rc-web.service.d/zzz-kitkat.conf` eski `--base-pwm 75 --turn-boost 65 --turn-pwm-cap 142 --kp 4.5` parametrelerini içerir. `runtime/jetson/web_rc/web_control.py` içindeki 17 Aralık varsayılanları (`base_pwm=62, turn_boost=85, turn_pwm_cap=210, kp=8.5, kd=1.2`) farklıdır; Jetson üzerindeki `/etc/systemd/system/rc-web.service.d/` içeriğini kontrol et.
