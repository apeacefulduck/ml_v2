# Otonom RC Araç — Sıfırdan CNN Tabanlı Şerit Takibi ve Trafik İşareti Algılama

**Kocaeli Üniversitesi — Makine Öğrenmesi Dersi Projesi (2026–2027 Güz)**  
**Ekip:** Taha Akbulut, Mert Uzun  
**Güncelleme:** 17 Aralık 2026

Bu depo, tamamen ekip tarafından toplanan veri setleriyle **sıfırdan eğitilmiş (pretrained ağırlık / transfer öğrenme kullanılmadan)** üç ayrı PyTorch CNN modeli ve **ESP32-S3 üzerinde bağımsız yerel engel güvenliği** içeren otonom RC araç prototipinin temiz sürüm kopyasıdır.

- **`LaneCNN` (`224×128`, `kitkatv3`):** Kamera görüntüsünden (üstten `%15` kırpılmış) hedef nokta `(x, y)` ve geçerlilik tahmini yapar (`175,535` parametre).
- **`SignCNN STOP v2` (`512×288`):** Tam kareden `STOP` tabelasını tek sınıf anchor-free dedektörle algılar (`526,350` parametre); algılama sonrası `1.0s` gecikmeyle duruş tetikler (`min_score = 0.70`).
- **`SignCNN Crosswalk v2` (`512×288`):** Tam kareden yaya geçidini algılar (`526,350` parametre); algılama sonrası `2.0s` gecikmeyle duruş tetikler (model eşiği `0.2775`).
- **Yerel Engel Güvenliği (ESP32-S3 N16R8):** `VL53L0X` ToF sensörüyle `≤ 20 cm` mesafede kural tabanlı acil duruş ve `500 ms` komut watchdog'u uygular. Jetson veya web arayüzü bu kararı geçersiz kılamaz.

---

## Sistem Blok Şeması

![Sistem Blok Şeması](docs/system_block_diagram.svg)

> Önceki şema ve README sürümleri `docs/archive/` klasöründe arşivlenmiştir (14 Ekim 2026 ve 29–30 Kasım 2026).

---

## Temel Belgeler

- **Donanım, Pin Eşlemesi ve Doğrulama Checklist'i:** [docs/HARDWARE_AND_WIRING.md](docs/HARDWARE_AND_WIRING.md)
- **Tam Çalışma Günlüğü (30 Eylül – 17 Aralık 2026):** [docs/CALISMA_GUNLUGU_TAM_20260930_20261217.md](docs/CALISMA_GUNLUGU_TAM_20260930_20261217.md)
- **Büyük Dosyalar ve Git LFS Raporu:** [docs/LARGE_FILES_AND_LFS.md](docs/LARGE_FILES_AND_LFS.md)
- **Dönem Sonu Sunumu:** [presentation/Otonom_RC_Arac_Donem_Sonu_Sunumu.pptx](presentation/Otonom_RC_Arac_Donem_Sonu_Sunumu.pptx)
- **STOP v1 Deney ve Jetson Benchmark Raporu:** [experiments/sign_stop_v1/STOP_DENEY_RAPORU.md](experiments/sign_stop_v1/STOP_DENEY_RAPORU.md)
- **Web Kontrol Kurulumu & Veri Toplama:** [runtime/jetson/web_rc/README.md](runtime/jetson/web_rc/README.md) · [runtime/jetson/web_rc/VERI_TOPLAMA.md](runtime/jetson/web_rc/VERI_TOPLAMA.md)
- **Proje Bağlamı ve Akademik Rapor:** [docs/AGENT_OTONOM_RC_ARAC_PROJE_BAGLAMI.md](docs/AGENT_OTONOM_RC_ARAC_PROJE_BAGLAMI.md) · [docs/AKADEMIK_SUNUM_VE_DENEY_RAPORU.md](docs/AKADEMIK_SUNUM_VE_DENEY_RAPORU.md)

---

## Model ve Performans Özeti

Aşağıdaki tüm değerler doğrudan `experiments/**/metrics.json`, `test_metrics.json` ve `jetson_benchmark.json` dosyalarından alınmıştır.

### 1. Şerit Takibi (`LaneCNN` — `1280×720` Piksel Hatası)

> **Not:** Farklı veri seti sürümleri (pilot, full, `track_v2`, `kitkat`) farklı test kümelerine sahiptir; karşılaştırmalar aynı test bölümü bağlamında yorumlanmalıdır. Tüm eğitimlerde `SmoothL1Loss(beta=0.05)` ve üstten `%15` kırpma kullanılmıştır.

| Deney | Giriş | Parametre | Split (Tr/Val/Test) | `x` MAE (px) | `y` MAE (px) | 2D Öklid Ort. (px) | 2D Öklid Med. (px) | P90 / RMSE (px) |
|---|---|---:|---|---:|---:|---:|---:|---:|
| `lane_baseline` | `160×90` | 175,406 | 226 / 56 / 58 | 65.75 | 38.16 | 80.00 | 58.69 | 156.49 / 99.57 |
| `lane_exp2_224x128` | `224×128` | 175,406 | 226 / 56 / 58 | 39.28 | 24.75 | 51.24 | 37.20 | 113.69 / 69.76 |
| `lane_exp4_full_224x128` | `224×128` | 175,406 | 603 / 189 / 141 | 90.09 | 40.03 | 107.14 | 84.54 | 206.44 / 136.17 |
| `lane_exp6_manual_224x128` | `224×128` | 175,406 | 813 / 200 / 184 | 91.31 | 27.81 | 102.21 | 56.51 | 247.43 / 146.45 |
| `lane_track_v2_relabel_224x128` | `224×128` | 175,535 | 547 / 121 / 191 | 67.19 | 7.67 | 68.87 | 55.35 | 135.68 / 89.54 |
| `lane_kitkat_224x128` | `224×128` | 175,535 | 441 / 335 / 66 | 56.33 | 6.16 | 57.67 | 43.50 | 115.10 / 78.77 |
| `lane_kitkatv2_224x128` | `224×128` | 175,535 | 227 / 51 / 60 | 69.84 | 13.55 | 73.23 | 55.32 | 164.67 / 96.98 |
| **`lane_kitkatv3_224x128` (sahada seçilen)** | **`224×128`** | **175,535** | **526 / 116 / 76** | **70.39** | **8.66** | **71.68** | **67.64** | **135.38 / 86.38** |

### 2. Trafik İşareti Algılama (`SignCNN` — `526,350` Parametre)

| Model / Değerlendirme | Giriş | Split (Tr/Val/Test) | Eşik / NMS | AP50 / mAP50 | AP75 | AP50:95 | P / R / F1 | TP / FP / FN | Negatif Yanlış Alarm |
|---|---|---|---|---:|---:|---:|---|---|---:|
| `sign_stop_v1` (`STOP_v1` test) | `384×216` | 394 / 60 / 95 | `0.8371` / `0.45` | 1.0000 | 1.0000 | 0.8426 | 1.0000 / 1.0000 / 1.0000 | 50 / 0 / 0 | 0 / 45 |
| **`sign_stop_v2` (`STOP_v2` test)** | **`512×288`** | **518 / 95 / 128** | **`0.6739` / `0.45`** | **1.0000** | **1.0000** | **0.8202** | **0.9804 / 1.0000 / 0.9901** | **50 / 1 / 0** | **1 / 78** |
| `sign_crosswalk_v1` (v1 test) | `512×288` | 390 / 47 / 78 | `0.2000` / `0.20` | 0.7938 | 0.1953 | 0.3277 | 0.8261 / 0.7600 / 0.7917 | 38 / 8 / 12 | 0 / 28 |
| `sign_crosswalk_v2` (`eval_on_v1_test`) | `512×288` | 444 / 57 / 78 | `0.2775` / `0.20` | 0.8702 | 0.3223 | 0.3833 | 0.9167 / 0.6600 / 0.7674 | 33 / 3 / 17 | 0 / 28 |
| **`sign_crosswalk_v2` (v2 test)** | **`512×288`** | **444 / 57 / 93** | **`0.2775` / `0.20`** | **0.8903** | **0.2767** | **0.3467** | **0.9333 / 0.6885 / 0.7925** | **42 / 3 / 19** | **0 / 32** |

### 3. Jetson Orin Nano Super Çıkarım Ölçümü (`cuda:0` FP32, 2-Model)

Kaynak: `experiments/sign_stop_v1/jetson_benchmark.json` (sentetik `1280×720`, 200 kare, 30 ısınma, `lane_kitkatv3` + `sign_stop_v1`, PyTorch `2.13.0+cu132`, motorlar kapalı).

| Senaryo | Kontrol FPS | Lane GPU p50 / p95 | STOP GPU p50 / p95 | Döngü p50 / p95 | Peak VRAM (Alloc / Res) |
|---|---:|---:|---:|---:|---:|
| Şerit Tek Başına | 113.31 FPS | 2.67 / 2.95 ms | — | 8.77 / 9.42 ms | 17.69 / 28.0 MiB |
| İki Model Senkron | 43.04 FPS | 2.87 / 3.20 ms | 3.91 / 4.30 ms | 22.73 / 24.31 ms | 20.39 / 30.0 MiB |
| **İki Model Asenkron Gözlem** | **95.86 FPS** | **3.14 / 4.07 ms** | **4.32 ms (son)** | **10.20 / 12.39 ms** | **26.60 / 34.0 MiB** |

> TensorRT FP16 motoru `--use-trt` bayrağıyla opsiyoneldir. **3-model eş zamanlı (`Lane` + `STOP v2` + `Crosswalk v2`) FPS henüz ölçülmemiştir.**

---

## Nihai Sürüş ve İşaret Aksiyon Ayarları (17 Aralık 2026)

### Şerit Kontrol Varsayılanları (`runtime/jetson/web_rc/web_control.py`)

| Parametre | Varsayılan Değer | Parametre | Varsayılan Değer |
|---|---:|---|---:|
| `base_pwm` | `62` | `deadband` | `0.09` |
| `turn_boost` | `85` | `corner_slowdown` | `0.0` |
| `turn_pwm_cap` | `210` | `min_corner_scale` | `0.6` |
| `kp` | `8.5` | `min_outer_pwm` | `106` |
| `kd` | `1.2` | `min_inner_pwm` | `-80` |
| `ema_alpha` | `0.4` | `ckpt` | `checkpoints/lane_kitkatv3_224x128_best.pt` |

### İşaret Aksiyon Varsayılanları (`runtime/jetson/web_rc/lane_autonomous_web.py`)

- **STOP:** `delay_sec = 1.0 s`, `min_score = 0.70`, `confirm_frames = 1`, `hold_sec = 0.0` (kilitli tam duruş), `cooldown_sec = 4.0 s`.
- **Crosswalk (Yaya Geçidi):** `delay_sec = 2.0 s`, `min_score = 0.0` (model eşiği `0.2775` kullanılır), `confirm_frames = 1`, `hold_sec = 0.0` (kilitli tam duruş), `cooldown_sec = 4.0 s`.

---

## Klasör Yapısı

```text
ML-2026-release/
├── checkpoints/                  # 24 adet eğitilmiş .pt ağırlığı (0.16–2.03 MB)
├── data/                         # Şerit, STOP_v2 ve crosswalk veri setleri
├── docs/
│   ├── system_block_diagram.svg  # Güncel sistem blok şeması (17 Aralık 2026)
│   ├── HARDWARE_AND_WIRING.md    # Pin eşlemesi, BOM ve doğrulama checklist'i
│   ├── LARGE_FILES_AND_LFS.md    # Büyük dosya ve Git LFS kota raporu
│   ├── CALISMA_GUNLUGU_TAM_20260930_20261217.md
│   └── archive/                  # Eski şemalar ve önceki README sürümleri
├── experiments/                  # Metrikler, loss/PR grafikleri ve test overlay'leri
├── firmware/
│   └── esp32_s3/
│       ├── test.jetson.ino       # Aktif Jetson uyumlu firmware (500 ms watchdog)
│       └── calisankod.ino        # Eski tek başına WASD test firmware'i
├── ml/
│   ├── lane/                     # LaneCNN veri bölme, model ve eğitim
│   ├── signs/                    # SignCNN model, eğitim, gözlemci ve aksiyon denetleyici
│   └── wakeword/                 # Yardımcı araç (ana sunum kapsamı dışında)
├── presentation/                 # Dönem sonu sunumu (.pptx)
├── runtime/
│   └── jetson/
│       ├── systemd/              # rc-web.service ve drop-in yapılandırmaları
│       └── web_rc/               # Web kontrol arayüzü, rc-web.env.example, testler
├── tools/
│   ├── capture/                  # Kamera veri toplama araçları
│   ├── labeling/                 # (x, y) hedef nokta etiketleyici
│   └── sim/                      # Yardımcı simülasyon aracı (ana sunum kapsamı dışında)
├── .gitattributes                # Git LFS uzantı kuralları
├── .gitignore
└── requirements.txt
```

> **Kapsam Notu:** `ml/wakeword/` ve `tools/sim/` geliştirme sürecinde oluşturulmuş yardımcı araçlar olarak depoda tutulmuştur; dönem sonu ana sunum kapsamının dışındadır.

---

## Kurulum ve Çalıştırma

### 1. Eğitim Ortamı (Windows PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\pip.exe install -r requirements.txt

# Şerit verisi bölme ve LaneCNN eğitimi
.\.venv\Scripts\python.exe ml\lane\split.py
.\.venv\Scripts\python.exe -m ml.lane.train

# İşaret modelleri eğitimi
.\.venv\Scripts\python.exe -m ml.signs.train
.\.venv\Scripts\python.exe -m ml.signs.train_crosswalk
```

### 2. ESP32-S3 Firmware (Arduino IDE)

1. `firmware/esp32_s3/test.jetson.ino` dosyasını açın.
2. Kütüphane Yöneticisinden **Pololu VL53L0X** kütüphanesini kurun (`Adafruit` değil).
3. Kart olarak `ESP32S3 Dev Module` seçip yükleyin.
4. Tekerlekler havadayken `115200 baud` seri monitörde `M,80,0`, `M,0,80`, `X` komutlarını ve `≤ 20 cm` engel duruşunu doğrulayın.

### 3. Jetson Web Kontrol Servisi (`rc-web.service`)

```bash
# 1. Örnek ortam dosyasını kopyalayın ve en az 24 karakterli güçlü bir token belirleyin
cp runtime/jetson/web_rc/rc-web.env.example runtime/jetson/web_rc/rc-web.env
chmod 600 runtime/jetson/web_rc/rc-web.env

# 2. Servis dosyasındaki yolları kendi Jetson ortamınıza göre kontrol edip kurun
sudo install -m 644 runtime/jetson/systemd/rc-web.service /etc/systemd/system/rc-web.service
sudo systemctl daemon-reload
sudo systemctl enable --now rc-web.service
```

Tarayıcıdan `http://JETSON_IP:8080/#ANAHTAR` adresini açın. Ayrıntılar için [runtime/jetson/web_rc/README.md](runtime/jetson/web_rc/README.md) dosyasına bakın.

---

## Büyük Dosyalar ve Git LFS

Bu sürüm paketi ham video ve veri setlerini içerdiği için GitHub'a yüklemeden önce Git LFS etkinleştirilmelidir:

```bash
git lfs install
```

Toplam boyut, `100 MB` sınırını aşan dosyalar ve GitHub Free LFS (`1 GB`) kota uyarısı için [docs/LARGE_FILES_AND_LFS.md](docs/LARGE_FILES_AND_LFS.md) belgesine bakın.
