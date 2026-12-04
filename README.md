# 📷 Tek Fotoğraftan Derinlik Tahmini (KITTI Depth)

Tek bir kamera fotoğrafından her pikselin kameraya uzaklığını (metre cinsinden) tahmin eden bir derin öğrenme modeli.
**Makine Öğrenmesi** dersi projesi · Öğr. Gör. İbrahim Ayaz

> **Görev:** 3B derinlik tahmini — Regresyon: KITTI Depth ile derinlik tahmin edin; MAE/RMSE ölçün.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-T4%20GPU-F9AB00?style=flat-square&logo=googlecolab&logoColor=white)

[![Colab'da Aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rabiahandil/kitti-derinlik-tahmini/blob/main/KITTI_derinlik_tahmini_projesi.ipynb)

---

## 📊 Sonuçlar (test kümesi: 154 kare, 3 farklı sürüş)

| Yöntem | MAE | RMSE |
|---|---|---|
| Tek ortalama (baz çizgi 1) | 7,45 m | 10,49 m |
| Satır ortalaması (baz çizgi 2) | 5,32 m | 8,78 m |
| **U-Net + ResNet-34** | **2,95 m** | **6,61 m** |

U-Net, en iyi baz çizgiye göre ortalama mutlak hatayı **%45** azaltıyor.

**Mesafeye göre hata (U-Net):**

| Mesafe | MAE | Piksellerin payı |
|---|---|---|
| 0–10 m | 0,86 m | %36,6 |
| 10–20 m | 1,92 m | %42,7 |
| 20–40 m | 5,79 m | %16,8 |
| 40–90 m | 21,99 m | %3,9 |

Yakın nesnelerde hata 1 metrenin altında. Uzaklık arttıkça hata hızla büyüyor, çünkü uzak nesneler fotoğrafta çok az piksel kaplıyor.

### Örnek tahminler (en iyi, orta ve en kötü test fotoğrafı)

![Örnek tahminler](gorseller/ornek_tahminler.png)

Fotoğraf başına MAE: en iyi **1,57 m**, ortanca **2,91 m**, en kötü **6,61 m**.

### Eğitim süreci

![Eğitim süreci](gorseller/egitim_sureci.png)

### 3B nokta bulutu

Tahmin edilen mesafe haritası, kamera parametreleriyle 3B uzaya geri izdüşürüldü ve gerçek LiDAR ölçümüyle karşılaştırıldı.

![3B nokta bulutu](gorseller/nokta_bulutu_3b.png)

---

## 🗂️ Veri

- **KITTI Depth Selection** (`val_selection_cropped`): 1000 kare, 13 sürüş, 352 × 1216 piksel
- Etiketler LiDAR'dan geliyor ve seyrek: piksellerin yalnızca ~%23'ünde gerçek mesafe var (5–80 m)
- **Sürüş bazlı bölme** (aynı sürüşün kareleri farklı kümelere düşmesin, veri sızıntısı olmasın diye):

| Küme | Kare | Sürüş |
|---|---|---|
| Eğitim | 689 | 4 |
| Doğrulama | 157 | 6 |
| Test | 154 | 3 |

## 🧠 Yöntem

- **Model:** U-Net, kodlayıcı olarak ImageNet'te ön-eğitimli ResNet-34 (`segmentation-models-pytorch`)
- **Çıkış:** softplus (mesafe her zaman pozitif)
- **Kayıp:** maskeli L1, yalnızca etiketli pikseller üzerinden
- **Eğitim:** Adam (lr = 1e-4), batch 4, 15 epoch, yatay aynalama ile veri artırma
- **En iyi model:** 12. epoch, doğrulama MAE = 2,79 m

## 📁 Dosyalar

| Dosya | İçerik |
|---|---|
| `KITTI_derinlik_tahmini_projesi.ipynb` | Açıklamalı, adım adım Colab not defteri: veri indirme → bölme → baz çizgiler → eğitim → test → örnek çıktılar → 3B nokta bulutu |
| `colab_calismasi_ciktili.ipynb` | Colab'da T4 GPU ile çalıştırılmış hali, tüm çıktı ve grafikleriyle |
| `gorseller/` | Eğitim grafiği, örnek tahminler, 3B nokta bulutu |
| `rapor/Proje_Raporu.pdf` | Proje raporu |
| `rapor/Sunum.pdf` | Sunum |

## 🚀 Çalıştırma

1. Yukarıdaki **Colab'da Aç** düğmesine tıkla.
2. **Çalışma zamanı → Çalışma zamanı türünü değiştir → T4 GPU** seç.
3. Hücreleri sırayla çalıştır. Veri indirme ~20 dakika, eğitim ~12 dakika sürer.

Eğitilmiş model dosyası (`en_iyi_model.pth`) boyutu nedeniyle depoya eklenmedi.

---

**Rabia Handil** · Bitlis Eren Üniversitesi, Bilgisayar Mühendisliği · 2026
