# Öğrenci Sınav Performansı — Veri Analizi ve Görselleştirme

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/AgileFaith07/python-students-performance/blob/main/notebooks/students_performance_analysis.ipynb)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square)

1000 lise öğrencisinin matematik, okuma ve yazma sınav sonuçlarını demografik ve sosyoekonomik değişkenlerle birlikte inceleyen **keşifsel veri analizi (EDA) ve görselleştirme** çalışması.

Projede **20 senaryolu veri sorgulaması** ve **10 farklı görselleştirme** iki tamamlayıcı bakış açısıyla bir araya getirilmiştir:
* **[@AgileFaith07](https://github.com/AgileFaith07):** Okul içi rehberlik ve ölçme-değerlendirme analizi (`Sorgu 1–10`, `Grafik 1–5`)
* **[@Suylakan](https://github.com/Suylakan):** Fırsat eşitliği, kurs, etüt ve burs destek programı analizi (`Sorgu 11–20`, `Grafik 6–10`)

---

## Veri Seti

* **Kaynak:** [Kaggle — Students Performance in Exams](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams)
* **Dosya:** [`data/StudentsPerformance.csv`](data/StudentsPerformance.csv)
* **Boyut & Kalite:** `1000` satır × `8` sütun · `0` eksik değer · `0` tekrarlayan kayıt
* **Kategorik Değişkenler (`5`):** `gender`, `race/ethnicity`, `parental level of education`, `lunch`, `test preparation course`
* **Sayısal Değişkenler (`3`):** `math score`, `reading score`, `writing score` (`0–100`)

> **Not:** Analizlerde ders geçme eşiği `50` puan alınmış, veri setinde doğrudan gelir bilgisi bulunmadığı için `lunch = free/reduced` sütunu ekonomik durum göstergesi olarak değerlendirilmiştir.

---

## Öne Çıkan Bulgular

* **Sözel–Sayısal Ayrışma:** Erkek öğrenciler matematikte (`+5.10`), kız öğrenciler okuma (`+7.14`) ve yazmada (`+9.16`) önde. Dersleri arasında `25+` puan uçurum yaşayan `9` öğrencinin tamamı kız ve tamamında en düşük ders Matematik.
* **Maddi Durum Etkisi:** Aynı aile eğitim düzeyinde bile standart yemek alan öğrenciler `6.3–12.0` puan önde. Ailesi yüksek lisans mezunu ama indirimli yemek alanların ortalaması (`67.11`), ailesi lise mezunu ama standart yemek alanlarla (`66.28`) neredeyse eşit.
* **Hazırlık Kursunun Fark Kapatma Gücü:** Kursu tamamlayan dezavantajlı öğrenciler (`67.76`), kurs almayan standart öğrencilerin (`68.30`) seviyesine ulaşıyor — ekonomik farkın **`%94.2`'si** kapanıyor.
* **Öncelikli Hedef Grup:** Hem dezavantajlı hem kurssuz `224` öğrenci okulun `%22.4`'ünü oluşturmasına rağmen tüm kalanların **`%44.7`'si** bu gruptan çıkıyor.
* **Hızlı Telafi Potansiyeli:** En az bir dersten kalan `188` öğrencinin **`%38.8`'i (`73` kişi)** hiçbir dersten `45` altına düşmeden yalnızca `1–5` puanla (`45–49` bandı) geçmeyi kaçırıyor.
* **Ders İlişkileri & Etüt Planı:** Okuma ve yazma arasında çok güçlü korelasyon var (`r = 0.955`), matematik daha ayrışık (`0.80–0.82`). Bu nedenle okuma–yazma tek sözel etütte birleştirilebilir, matematik ayrı planlanmalıdır.

---

## Grafik Galerisi

<details open>
<summary><b>Grafik 1–5 · @AgileFaith07 (Okul İçi Profil & Sınav Analizi)</b></summary>
<br>

1. **Genel Sınav Ortalaması Dağılımı (Histogram + KDE)** — Notlar `60–80` bandında yoğunlaşıyor (`ort: 67.77`); `103` öğrencinin genel ortalaması `50` altında.  
   <img src="images/grafik01_genel_dagilim.png" width="620" alt="Grafik 1">

2. **Cinsiyete Göre Sayısal–Sözel Eğilim (Gruplu Sütun)** — Kızların `%44.0`'ı sözel ağırlıklı, `%56.0`'ı dengeli; erkeklerin `%20.1`'i sayısal ağırlıklı.  
   <img src="images/grafik02_alan_egilimi_cinsiyet.png" width="620" alt="Grafik 2">

3. **Avantaj Skoru (`0 → 3`) ve Ders Ortalamaları (Çizgi Grafiği)** — Avantaj arttıkça üç derste de `+19` ile `+24` puan arası düzenli artış görülüyor.  
   <img src="images/grafik03_avantaj_skoru_egilim.png" width="620" alt="Grafik 3">

4. **Sosyal/Etnik Gruplara Göre Ders Ortalamaları (Yatay Sütun)** — `Grup A–D`'de en düşük ders Matematik iken yalnızca `Grup E`'de Matematik (`73.8`) birinci.  
   <img src="images/grafik04_gruplar_ders_bazli.png" width="620" alt="Grafik 4">

5. **Korelasyon Isı Haritası (Heatmap)** — Okuma–Yazma bağı `0.95`; Avantaj Skoru (`0.44`) tek başına aile eğitiminden (`0.24`) neredeyse iki kat güçlü.  
   <img src="images/grafik05_korelasyon_isi_haritasi.png" width="540" alt="Grafik 5">

</details>

<details>
<summary><b>Grafik 6–10 · @Suylakan (Fırsat Eşitliği & Destek Programı Analizi)</b></summary>
<br>

6. **Hazırlık Kursu ve Ekonomik Fark (Gruplu Sütun)** — Kurs alan dezavantajlı öğrenciler (`67.8`), kurssuz standart seviye hedef çizgisine (`68.3`) neredeyse ulaşıyor.  
   <img src="images/grafik06_kurs_ekonomik_fark.png" width="620" alt="Grafik 6">

7. **Belge ve Geçme Durumu (Pasta Grafiği)** — `%45.9` Takdir/Teşekkür, `%35.3` belgesiz geçti, `%18.8` (`188` öğrenci) en az bir dersten kaldı.  
   <img src="images/grafik07_belge_durumu.png" width="460" alt="Grafik 7">

8. **Ebeveyn Eğitimine Göre Kalma Oranı (Yatay Sütun)** — Lise ve altı grupta kalma oranı `%25` bandında, yüksek lisansta `%10.2`'ye düşüyor.  
   <img src="images/grafik08_ebeveyn_egitimi_kalma.png" width="620" alt="Grafik 8">

9. **Matematik Puan Dağılımı (Kutu Grafiği)** — Kurssuz dezavantajlı grupta matematikten kalma oranı `%32.1`, kurslu standart grupta `%1.8`.  
   <img src="images/grafik09_matematik_dagilimi.png" width="620" alt="Grafik 9">

10. **Etüt Yönlendirme Haritası (Saçılım Grafiği)** — `66` sadece matematik, `33` sadece sözel, `69` genel destek grubu.  
    <img src="images/grafik10_etut_haritasi.png" width="520" alt="Grafik 10">

</details>

---

## Kullanılan Teknolojiler

| Kütüphane | Kullanım Alanı |
| :--- | :--- |
| **Pandas** | Veri okuma, temizlik kontrolleri, türetilmiş sütunlar, `groupby`, `pivot_table`, `crosstab`, korelasyon |
| **NumPy** | Koşullu sınıflandırma (`np.where`, `np.select`), yüzdelik dilim (`np.percentile`), yuvarlama |
| **Matplotlib** | Çizgi/pasta/yatay sütun grafikleri, referans çizgileri, etiketler ve PNG dışa aktarımı |
| **Seaborn** | Histogram + KDE, gruplu sütun, kutu grafiği, saçılım grafiği ve korelasyon ısı haritası |

---

## Klasör Yapısı & Çalıştırma

```text
python-students-performance/
├── data/
│   └── StudentsPerformance.csv
├── images/
│   └── grafik01_...png  →  grafik10_...png
├── notebooks/
│   └── students_performance_analysis.ipynb
├── .gitignore
└── README.md
```

* **Google Colab (Önerilen):** Yukarıdaki **Open in Colab** butonuna tıklayıp doğrudan tarayıcıda çalıştırabilirsiniz.
* **Yerel Ortam:**
  ```bash
  git clone https://github.com/AgileFaith07/python-students-performance.git
  cd python-students-performance
  pip install pandas numpy matplotlib seaborn jupyter
  jupyter notebook notebooks/students_performance_analysis.ipynb
  ```

## Katkıda Bulunanlar

* **[@AgileFaith07](https://github.com/AgileFaith07)** — Ortak veri inceleme/ön işleme, `Sorgu 1–10`, `Grafik 1–5`
* **[@Suylakan](https://github.com/Suylakan)** — `Sorgu 11–20`, `Grafik 6–10`
