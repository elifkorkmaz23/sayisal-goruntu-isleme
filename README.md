# Sayısal Görüntü İşleme: Hücre Segmentasyonu ve Sayımı

Bu projede klasik görüntü işleme yöntemleriyle mikroskop görüntülerindeki hücreler sayıldı. Başlangıç yöntemi Otsu ve bağlı bileşen sayımıdır. Doğrulamada seçilen A yöntemi CLAHE, Gaussian 5x5, Otsu, eliptik genişletme 5x5 ve 8 komşuluklu bağlı bileşen sayımından oluşur.

## Veri ve kurulum
- Veri seti: [Fluo-N2DH-GOWT1 eğitim arşivi](https://data.celltrackingchallenge.net/training-datasets/Fluo-N2DH-GOWT1.zip). Resmî test arşivi kullanılmaz.
- Seed: 29049. Eğitim arşivinden 10 geliştirme, 5 doğrulama ve 15 test karesi seçildi.
- Colab'da main.ipynb dosyasını açın. İlk hücre eğitim arşivini indirir. Yerel Jupyter için önce pip install -r requirements.txt komutunu çalıştırın; Colab'a özel indirme ve yükleme hücrelerini atlayın.

## Çalıştırma sırası
1. Arşivi açın ve kareleri seçin. Geliştirme ve doğrulama deneylerini sırayla çalıştırın.
2. Son ayarları ve referansları açmadan üretilen test tahminlerini ayrı kaydedin. Teslimdeki özgün kayıt: f861391.
3. Test değerlendirmesini kaydedilmiş tahmin dosyasıyla çalıştırın. Arşiv yedekleme, dosya indirme ve geri yükleme hücreleri değerlendirme için zorunlu değildir. Yeniden çalıştırmada süreler değişebilir; özgün kilitli CSV'nin üzerine yazılan bir dosyayı GitHub'a yüklemeyin.

## Dosyalar
- selected_frames.csv: kare seçimi ve gruplar.
- experiments.csv: 19 geliştirme deneyi ve bunların MAE değerleri.
- validation_results.csv: üç adayın doğrulama ölçümleri.
- final_pipeline.json ve test_predictions_locked.csv: kilitli ayarlar ve referanstan bağımsız tahminler.
- test_results.csv ve test_summary.csv: kare bazında test sonuçları ve özet ölçümler.

Ham görüntüler, referans maskeleri ve bunları içeren görseller bu depoda paylaşılmaz. Görsel karşılaştırmalar teknik raporda sunulur.
