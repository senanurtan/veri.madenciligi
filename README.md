# MovieLens 100K Film Öneri Sistemi ve Keşifsel Veri Analizi (EDA)

Bu çalışma, **MovieLens 100K** veri seti üzerinde keşifsel veri analizi (EDA) gerçekleştiren ve **Kullanıcı-Öğe (User-Item) İşbirlikçi Filtreleme (Cosine Similarity)** yaklaşımıyla film önerileri üreten bir veri madenciliği projesidir.

## Veri Seti ve Proje Yapısı

MovieLens 100K veri seti; kullanıcıların filmlere verdiği puanları, film metadata/tür bilgilerini ve temel kullanıcı özelliklerini içerir.

```text
veri.madenciligi/
├── ml-100k/              # MovieLens 100K ham veri dosyaları (u.data, u.item, u.genre vb.)
├── proje_analiz.ipynb    # Veri ön işleme, EDA, modelleme ve öneri fonksiyonları
├── eda_ozet.png          # Keşifsel veri analizi özet görselleştirmesi
├── .gitignore            # Sanal ortam ve geçici dosyalar için hariç tutma listesi
└── README.md             # Proje dokümantasyonu
```

## Keşifsel Veri Analizi (EDA)

Veri setindeki puan dağılımları, etkileşim yoğunluğu ve film türlerine göre dağılım `proje_analiz.ipynb` içinde analiz edilmiş ve özet grafik olarak kaydedilmiştir:

![Keşifsel Veri Analizi Özeti](eda_ozet.png)

## Yöntem ve Öneri Mekanizması

* **Benzerlik Ölçütü:** Kullanıcı-Öğe etkileşim yapısı üzerinde **Kosinüs Benzerliği (Cosine Similarity)** kullanılarak benzerlik hesaplamaları yapılmıştır.
* **Filtreleme ve Özelleştirme:** Öneri sistemi; kullanıcının ilgilendiği **film türüne (genre)** ve güvenilirlik/popülerlik için **minimum puanlanma sayısına (rating count)** göre sonuçları filtreleyebilecek şekilde tasarlanmıştır.
* **Değerlendirme:** Model doğruluğu test seti üzerinde hata metrikleri ile ölçülmüştür.

## Model Performansı

| Metrik | Değer | Açıklama |
| :--- | :--- | :--- |
| **RMSE** | `1.0126` | Kök Ortalama Kare Hata |
| **MAE** | `0.8065` | Ortalama Mutlak Hata |

## Kurulum ve Çalıştırma

1. Depoyu klonlayın:
   ```bash
   git clone [https://github.com/senanurtan/veri.madenciligi.git](https://github.com/senanurtan/veri.madenciligi.git)
   cd veri.madenciligi
   ```
2. Gerekli kütüphaneleri kurun (`numpy`, `pandas`, `matplotlib`, `scikit-learn`, `jupyter`).
3. `proje_analiz.ipynb` dosyasını açarak hücreleri sırayla çalıştırın.

## Notlar ve Sınırlılıklar

* İşbirlikçi filtreleme yaklaşımlarında etkileşim matrisindeki seyreklik (sparsity) ve az puan almış öğeler öneri kalitesini etkileyebilir; bu nedenle öneri aşamasında puan adedi filtresi eklenmiştir.
