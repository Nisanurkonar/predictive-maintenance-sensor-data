# predictive-maintenance-sensor-data
Sensör verilerini kullanarak makinelerde oluşabilecek arızaları önceden tahmin etmek.
Proje Hakkında

Bu projede, makine sensör verileri kullanılarak olası makine arızalarının önceden tahmin edilmesi amaçlanmıştır. Kestirimci bakım yaklaşımı sayesinde arızalar gerçekleşmeden önce tespit edilerek bakım maliyetlerinin azaltılması ve üretim sürekliliğinin sağlanması hedeflenmektedir.

Proje kapsamında AI4I 2020 Predictive Maintenance veri seti kullanılarak bir makine öğrenmesi modeli geliştirilmiştir. Model, makinenin arızalanıp arızalanmayacağını sınıflandırma yöntemi ile tahmin etmektedir.

Veri Seti

Bu projede kullanılan veri seti:

AI4I 2020 Predictive Maintenance Dataset

Veri seti endüstriyel makinelerden elde edilmiş sensör verilerinin simülasyonunu içermektedir.

Kullanılan Özellikler

Hava sıcaklığı

İşlem sıcaklığı

Dönme hızı

Tork değeri

Takım aşınması

Makine tipi

Hedef Değişken

Makine arızası

0 : Arıza yok

1 : Arıza var

Kullanılan Teknolojiler

Python

Pandas

NumPy

Scikit-learn

Matplotlib

Google Colab

Proje Aşamaları
1. Veri Yükleme

Veri seti Pandas kütüphanesi kullanılarak projeye dahil edilmiştir ve veri yapısı incelenmiştir.

2. Veri Ön İşleme

Gereksiz sütunlar kaldırılmıştır

Eksik veri kontrolü yapılmıştır

Kategorik veriler sayısal formata dönüştürülmüştür

Model eğitimi için veri ölçeklendirme işlemi uygulanmıştır

3. Model Eğitimi

Makine arızasını tahmin etmek için Random Forest sınıflandırma algoritması kullanılmıştır. Veri seti eğitim ve test verisi olarak ikiye ayrılmıştır.

4. Model Değerlendirme

Model performansı aşağıdaki metrikler ile değerlendirilmiştir:

Accuracy

Confusion Matrix

Classification Report

Proje Sonucu

Geliştirilen model yüksek doğruluk oranı ile makine arızalarını tahmin edebilmektedir. Bu sonuç, kestirimci bakım uygulamalarının endüstride verimliliği artırabileceğini göstermektedir.

Projenin Amacı

Bu proje, makine öğrenmesi tekniklerinin endüstriyel bakım süreçlerinde nasıl kullanılabileceğini göstermek amacıyla geliştirilmiştir. Aynı zamanda veri analizi, veri ön işleme ve model geliştirme süreçlerinde pratik deneyim kazanılması hedeflenmiştir.

Geliştirilebilecek Alanlar

Farklı makine öğrenmesi algoritmalarının denenmesi

Model performansının artırılması

Gerçek zamanlı veri ile model entegrasyonu

Derin öğrenme modellerinin uygulanması

Geliştirici

Nisa Konar
Konya Teknik Üniversitesi
Yapay Zeka ve Makine Öğrenmesi Bölümü Öğrencisi
