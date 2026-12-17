# Büyük Dosyalar ve Git LFS Raporu

**Tarih:** 17 Aralık 2026  
**Toplam Release Paketi (`ML-2026-release`):** **9,801** dosya, **2.21 GB (2260.8 MB)**

> **GitHub Free Git LFS Kotası Uyarısı:** GitHub ücretsiz hesaplarda Git LFS kotası **1 GB depolama / 1 GB aylık bant genişliği** ile sınırlıdır. Ayrıca GitHub tek bir dosya için **100 MB sert sınır** (50 MB uyarı) uygular ve standart depoların **1 GB** (ideal olarak < 5 GB) altında tutulmasını önerir. Aşağıdaki toplam LFS boyutu 1 GB'ı aşıyorsa `.gitignore` içindeki opsiyonel `data/**/*.avi`, `data/**/*.mp4`, `data/**/*.zip` satırlarını açarak büyük ham videoları dışarıda bırakabilir veya GitHub LFS veri paketi kullanabilirsiniz.

---

## 1. Üst Düzey Klasör Özeti

| Klasör | Dosya Sayısı | Toplam Boyut |
|---|---:|---:|
| `data` | 9,174 | 2.13 GB (2176.6 MB) |
| `experiments` | 515 | 61.48 MB |
| `checkpoints` | 24 | 21.26 MB |
| `presentation` | 1 | 488.8 KB |
| `runtime` | 32 | 425.7 KB |
| `docs` | 12 | 293.8 KB |
| `ml` | 28 | 221.9 KB |
| `tools` | 9 | 124.0 KB |
| `firmware` | 2 | 17.1 KB |
| `(kök dosyalar)` | 4 | 12.0 KB |
| **Toplam** | **9,801** | **2.21 GB (2260.8 MB)** |

### `data/` Alt Klasör Dağılımı

| Alt Klasör | Dosya Sayısı | Toplam Boyut |
|---|---:|---:|
| `data/lane` | 6,936 | 1.93 GB (1975.4 MB) |
| `data/STOP_v2` | 745 | 81.19 MB |
| `data/crosswalk_ready_20261211` | 1,189 | 65.32 MB |
| `data/stop_v2_hard_negatives` | 219 | 45.19 MB |
| `data/crosswalk_v2_sessions` | 85 | 9.46 MB |

---

## 2. 50 MB ve Üzeri Dosyalar

| Dosya | Boyut | Durum |
|---|---:|---|
| `data/lane/track_v2/raw_videos/v2_aydinlik_elle_01.avi` | 224.75 MB | **ZORUNLU Git LFS** — GitHub 100 MB sert sınırı aşılıyor |
| `data/lane/raw_videos/session_20261129_011518_141649.avi` | 96.11 MB | Önerilen Git LFS — GitHub 50 MB uyarısı |
| `data/lane/kitkatv3/zips/kitkatv3_viraj_duzeltme_20261205.zip` | 65.14 MB | Önerilen Git LFS — GitHub 50 MB uyarısı |
| `data/lane/raw_videos/session_20261128_002835_286035.avi` | 63.60 MB | Önerilen Git LFS — GitHub 50 MB uyarısı |

---

## 3. Model Checkpoint Dosyaları (`.pt`)

- **Toplam `.pt` dosya sayısı:** 24 adet
- **Toplam boyut:** 21.26 MB (her biri **0.16 MB – 2.03 MB** aralığında)
- `.pt` dosyaları `.gitattributes` içinde `filter=lfs` ile tanımlanmıştır; ancak hepsi 2.1 MB'ın altında olduğundan toplam yükleri oldukça düşüktür.

---

## 4. Uzantıya Göre Git LFS İzlenen Toplam Boyut

| Uzantı | Dosya Sayısı | Toplam Boyut |
|---|---:|---:|
| `*.avi` | 19 | 674.68 MB |
| `*.engine` | 0 | 0 B |
| `*.mp4` | 0 | 0 B |
| `*.onnx` | 0 | 0 B |
| `*.pt` | 24 | 21.26 MB |
| `*.pth` | 0 | 0 B |
| `*.zip` | 30 | 347.90 MB |
| **Toplam LFS** | **73** | **1.02 GB (1043.8 MB)** |

---

## 5. Kopyalanmayan (Hariç Tutulan) Dosya ve Klasörler

Aşağıdaki öğeler orijinal çalışma klasöründe (`machine learning`) bırakılmış, release kopyasına **dahil edilmemiştir** (orijinal klasörde hiçbir değişiklik yapılmamıştır):

| Öğe | Dosya Sayısı | Boyut | Hariç Tutma Nedeni |
|---|---:|---:|---|
| `.venv/` | 22,594 | 4.25 GB (4352.0 MB) | Python sanal ortamı (yerelde `requirements.txt` ile kurulur) |
| `.git/` | 41 | 50.62 MB | Eski Git geçmişi ve nesne deposu (temiz release kopyası oluşturuldu) |
| `__pycache__/ (*.pyc, *.pyo)` | 45 | 919.2 KB | Python derlenmiş önbellek dosyaları |
| `logs/` | 56 | 2.53 GB (2592.1 MB) | Yerel çalışma ve sürüş günlükleri |
| `test2.mp4` | 1 | 55.31 MB | Büyük ham test videosu (kapsam dışı) |
| `WhatsApp Video 2026-11-30 at 20.54.12.mp4` | 1 | 6.27 MB | Kişisel/ham WhatsApp videosu (kapsam dışı) |
| `RSG_2026_Sorular_Ornekler_Ozet.md` | 1 | 58.7 KB | İlgisiz ders/sınav notu (kapsam dışı) |

> Ayrıca `*.env`, `*.credentials`, `*.key`, `*.pem` ve `*.tmp` dosyaları kopyalama sırasında hariç tutulmuştur.
