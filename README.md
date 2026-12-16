# CIFAR-10 Görüntü Sınıflandırma: MLP ile CNN Karşılaştırması

**BIL485 Derin Öğrenme – Dönem Projesi** · Ömer Faruk Karasan (22120205053) · Bireysel proje

32×32 piksellik renkli fotoğrafları 10 sınıftan birine (uçak, otomobil, kuş, kedi, geyik, köpek, kurbağa, at, gemi, kamyon) atayan bir evrişimli sinir ağı (CNN) eğitildi ve tam bağlı bir MLP taban çizgisiyle karşılaştırıldı.

## Sonuçlar (test kümesi, 10.000 görüntü)

| Model | Test doğruluğu | Makro F1 | Parametre | Eğitim |
|---|---|---|---|---|
| MLP (taban çizgisi) | %43,8 | %42,4 | 1.707.274 | 20 epoch, 37 sn |
| **CNN (bu çalışma)** | **%85,6** | **%85,4** | **306.154** | 40 epoch, 407 sn |

En zor sınıf kedi (F1 %71,7); en çok karıştırılan çiftler kedi → köpek (103) ve kedi → kurbağa (102). Taşıtlarda F1 %90'ın üzerinde.

## Veri ve yöntem

* **Veri:** CIFAR-10 (Krizhevsky, 2009), `keras.datasets.cifar10`. 45.000 eğitim, 5.000 doğrulama (her sınıftan 500, katmanlı), 10.000 test.
* **Ön işleme:** Pikseller 0–1 aralığına ölçeklenir; eğitimde yatay çevirme ve %10 kaydırma ile veri artırma.
* **CNN:** 3 evrişim bloğu (32 → 64 → 128 filtre; her blokta 2× Conv 3×3, BatchNorm, ReLU, MaxPool, Dropout), Global Average Pooling, Dense 128, Softmax 10.
* **Eğitim:** Adam (öğrenme oranı 1e-3), seyrek kategorik çapraz entropi, batch 128, en fazla 40 epoch, doğrulama kaybına göre öğrenme oranı azaltma ve erken durdurma. Test kümesine yalnızca en sonda bakıldı.

## Çalıştırma

1. `BIL485_CIFAR10_CNN.ipynb` dosyasını Google Colab'da açın.
2. Çalışma zamanı → Çalışma zamanı türünü değiştir → **T4 GPU**.
3. Çalışma zamanı → **Tümünü çalıştır** (yaklaşık 8–9 dakika). Sabit tohum: `SEED = 42`.
4. Son hücre, fotoğraf yükleyip tahmin alınabilen bir Gradio demo arayüzü açar.

Gereksinimler: TensorFlow 2.x, scikit-learn, matplotlib, pandas, gradio (Colab'da hazır; gradio hücre içinde kurulur).

## Kaynaklar

* Krizhevsky, A. (2009). *Learning Multiple Layers of Features from Tiny Images.*
* Coates, A., Lee, H., Ng, A. Y. (2011). An Analysis of Single-Layer Networks in Unsupervised Feature Learning. *AISTATS.*
* He, K., Zhang, X., Ren, S., Sun, J. (2016). Deep Residual Learning for Image Recognition. *CVPR.*
* Dosovitskiy, A. vd. (2021). An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale. *ICLR.*
