# Kısa Sesli Komutların Spektrogram Tabanlı Derin Öğrenme Modelleriyle Sınıflandırılması

1 saniyelik ses kayıtlarını 8 komuttan birine (`down, go, left, no, right, stop, up, yes`) atayan derin öğrenme modelleri. Ses, spektrograma dönüştürülerek bir görüntü sınıflandırma problemi olarak ele alındı ve üç model karşılaştırıldı.

**Makine ve Derin Öğrenme Uygulamaları eğitimi kapsamında hazırlanmış bir proje çalışmasıdır.**

[![Colab'da aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1EVKWafAaBviLVWwB8CJKnI3fIfg1eD2A?usp=sharing)

## Öne çıkanlar

- **Konuşmacıya göre veri bölme:** Aynı kişinin sesi hem eğitim hem test kümesinde yer almaz. Test sonucu, modelin hiç duymadığı seslerdeki başarısını ölçer.
- **Kademeli model karşılaştırması:** Dense temel model → basit CNN → log-mel girdili, BatchNorm'lu geliştirilmiş CNN.
- **Gürültü dayanıklılık testi:** Veri artırmalı model, gürültü ile konuşmanın eşit güçte olduğu koşulda (0 dB) bile %85,4 accuracy'yi korudu.
- **Hata analizi:** Modelin en kararsız olduğu hataların, veri setindeki içi boş (konuşma içermeyen) kayıtlardan kaynaklandığı, kayıtlar dinlenerek doğrulandı.

## Sonuçlar (test kümesi, 746 kayıt)

| Model | Girdi | Parametre | Accuracy | Macro F1 | 0 dB gürültüde accuracy |
|---|---|---|---|---|---|
| A – Dense | STFT | 132.232 | 0,690 | 0,688 | 0,389 |
| B – Basit CNN | STFT | 1.625.608 | 0,855 | 0,855 | 0,161 |
| C – Geliştirilmiş CNN | Log-mel + veri artırma | 288.808 | 0,938 | 0,938 | **0,854** |
| C (artırmasız) | Log-mel | 288.808 | **0,944** | **0,944** | 0,637 |

İki C modeli temiz veride istatistiksel olarak ayırt edilemez (fark 4 kayıt). Gürültüye dayanıklılığı nedeniyle önerilen model, veri artırmalı C'dir.

![Gürültü dayanıklılık testi](figures/15_gurultu_dayaniklilik.png)

## Depo içeriği

| Dosya | Açıklama |
|---|---|
| `ses_komut_tanima.ipynb` | Tüm kod: veri keşfi, ön işleme, modeller, değerlendirme ve hata analizi (çıktılarıyla birlikte) |
| `figures/` | Notebook'un ürettiği tüm grafikler |
| `sonuclar.csv` | Modellerin test metrikleri |
| `gurultu_testi.csv` | Farklı gürültü seviyelerinde test accuracy'leri |
| `rapor.pdf` | Proje raporu |

## Nasıl çalıştırılır

1. Yukarıdaki **Colab'da aç** düğmesine tıklayın.
2. *Çalışma zamanı → Çalışma zamanı türünü değiştir → T4 GPU* seçin.
3. *Çalışma zamanı → Tümünü çalıştır*. Veri seti otomatik indirilir; tüm akış GPU ile yaklaşık 10–20 dakika sürer.

Not: GPU işlemleri ve veri artırmadaki rastgelelik nedeniyle tekrar çalıştırmalarda sonuçlar yaklaşık 1 puan değişebilir. Depodaki notebook çıktıları ve rapordaki sayılar aynı çalıştırmaya aittir.

## Kullanılan teknolojiler

Python · TensorFlow / Keras · scikit-learn · NumPy · pandas · Matplotlib · seaborn · Google Colab

## Veri seti

Warden, P. (2018). *Speech Commands: A Dataset for Limited-Vocabulary Speech Recognition.* [arXiv:1804.03209](https://arxiv.org/abs/1804.03209). Projede TensorFlow'un yayımladığı mini sürüm (8 komut, 8.000 kayıt) kullanılmıştır. Veri seti bu depoda bulunmaz; notebook çalıştırıldığında otomatik indirilir.
