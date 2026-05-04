# makine-ogrenmesi
göğüs kanseri
## Proje Özeti

Bu proje, hücre özelliklerine dayanarak tümörlerin **Kötü Huylu (Malignant)** veya **İyi Huylu (Benign)** olup olmadığını tahmin etmeyi amaçlamaktadır. Projede veri ön işleme, ölçeklendirme ve temel makine öğrenmesi sınıflandırma algoritmaları (Logistic Regression ve Random Forest) kullanılmış, modellerin performansları karşılaştırılmıştır.

## Kullanılan Teknolojiler ve Kütüphaneler

*   **Dil:** Python
*   **Geliştirme Ortamı:** Google Colab / Jupyter Notebook
*   **Veri Manipülasyonu:** Pandas
*   **Görselleştirme:** Matplotlib, Seaborn
*   **Makine Öğrenmesi:** Scikit-Learn

## Proje Adımları (İş Akışı)

1.  **Veri Ön İşleme (Data Preprocessing):** Modeli yanıltmaması adına hedef değişkenle ilgisi olmayan `id` ve boş olan `Unnamed: 32` sütunları veri setinden çıkarıldı. Hedef değişken olan `diagnosis` (teşhis) sütunundaki kategorik veriler sayısallaştırıldı: Kötü huylu (M) `1`, iyi huylu (B) `0` olarak etiketlendi.
2.  **Veri Görselleştirme:** Hedef değişkenin sınıflar arası dağılımı Seaborn kullanılarak görselleştirildi.
3.  **Özellik Ölçeklendirme (Feature Scaling):** Farklı birimlerdeki verilerin modeli domine etmesini engellemek için `StandardScaler` kullanılarak veriler standartlaştırıldı.
4.  **Model Eğitimi:** Veri seti %80 Eğitim (Train) ve %20 Test olacak şekilde ikiye ayrıldı. Lojistik Regresyon ve Random Forest algoritmaları kullanılarak modeller eğitildi.
5.  **Model Değerlendirmesi:** Modellerin performansı Doğruluk (Accuracy), Kesinlik (Precision), Duyarlılık (Recall) ve F1-Skoru gibi metriklerle değerlendirildi. Ayrıca modellerin hata türlerini analiz etmek için Karmaşıklık Matrisi (Confusion Matrix) çizdirildi.

## Sonuçlar

Test veri seti üzerinde yapılan değerlendirmede modeller şu doğruluk oranlarına ulaşmıştır:

*   **Lojistik Regresyon (Logistic Regression):** %97.37
*   **Rastgele Orman (Random Forest):** %96.49

Sonuçlar, Lojistik Regresyon algoritmasının bu veri seti üzerinde biraz daha iyi bir performans sergilediğini göstermektedir.
