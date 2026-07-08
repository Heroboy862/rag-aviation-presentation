# ✈️ Havayolu Misafir Hizmetlerinde RAG Teknolojisi ve Operasyonel Kusursuzluk

Bu proje, **Samsung Innovation Campus - Generative AI Module (Lab 3)** kapsamında geliştirilmiş interaktif bir web sunumu ve vaka analizidir. Projede, havacılık sektörü senaryoları üzerinden **Ön Eğitimli Genel Amaçlı Model (Baseline)** ile **Doküman Destekli Model (RAG - Retrieval-Augmented Generation)** arasındaki performans, doğruluk ve kurumsal güvenilirlik farkları canlı bir simülasyonla karşılaştırılmaktadır.

## 🚀 Canlı Sunum Linki
GitHub Pages üzerinde yayında olan interaktif sunumu tarayıcınızda görüntülemek ve ok tuşlarıyla deneyimlemek için tıklayın:
👉 **[Canlı Sunum Linki](https://github.com/Heroboy862/rag-aviation-presentation)** 

---

## 🎯 Projenin Amacı ve Vaka Senaryosu
Hata payının sıfır olduğu, teknik terim yoğun ve yüksek riskli (*high-stakes*) havacılık sektöründe genel amaçlı yapay zeka modellerinin kurumsal verileri ıskalama veya bilgi uydurma (*hallucination*) risklerini ortaya koymak. 

**Vaka Çalışması:** `X-Airlines` şirketine ait 3 hayali operasyonel el kitabı (Kayıp Bagaj Politikası, Gecikme & İkram Kuralları, Özel Hizmetler & Erişilebilirlik) sisteme yüklenmiş ve yapay zeka RAG mimarisiyle test edilmiştir.

### Simüle Edilen 3 Kritik Yolcu Senaryosu:
1. **Kayıp Bagaj Tazminatı:** Montreal Konvansiyonu genel limitlerine karşı şirket içi spesifik limitler (1300 USD) ve net başvuru süreleri.
2. **9 Saatlik Uçuş Rötarı:** Şirkete özel ikram kuponu marka/tutarı (`MealFlow-Voucher`, 250 TL) ve anlaşmalı konaklama (`Swissotel`) detayları.
3. **Geç Sandalye Bildirimi:** Operasyonel kısıtlamalar, 48 saatlik ön bildirim şartı ve son dakika taleplerinde yaşanabilecek 30 dakikalık boarding gecikme riski.

---

## 📊 Ölçüm ve Karşılaştırma Sonuçları (Lab 3 Analizi)

| Değerlendirme Kriteri | ❌ Baseline (Dokümansız Model) |  RAG (Doküman Destekli Model) |
| :--- | :--- | :--- |
| **1. Doğruluk (Accuracy)** | Genel internet bilgisi verdi, şirket özel kurallarını ıskaladı. | Şirket el kitabına sadık kalarak %100 doğru bilgi üretti. |
| **2. Belirginlik (Specificity)** | "Yemek kuponu ve otel verilir" gibi yuvarlak ifadeler kullandı. | "250 TL", "MealFlow-Voucher", "Swissotel" gibi somut veriler sundu. |
| **3. Kaynağa Dayalılık (Grounding)** | Cevap herhangi bir kurumsal belgeye dayanmıyordu. | Doğrudan yüklenen şirket dökümanlarına atıfta bulundu. |
| **4. Halüsinasyon Riski** | Bilmediği başvuru sürelerini tahmini olarak uydurdu (7-14 gün). | Bilgi kirliliği oluşmadı, net olarak "21 gün" kuralını verdi. |
| **5. Güvenilirlik (Trustworthiness)** | Bu yanıtla operasyonel işlem yapmak risk taşır. | Yer hizmetleri personeli bu yanıta güvenerek anında işlem yapabilir. |

---

## 🛠️ Kullanılan Teknolojiler
Sunum, herhangi bir harici kütüphaneye veya ağır sunucu tarafı koduna ihtiyaç duymadan, tamamen tarayıcı üzerinde en yüksek performansta çalışacak şekilde modern web standartlarıyla tasarlanmıştır:
* **HTML5** - Semantik sayfa yapısı ve slayt mimarisi
* **Tailwind CSS (CDN)** - Modern, responsive (mobil uyumlu) ve kurumsal koyu tema (dark mode) tasarımı
* **Vanilla JavaScript** - İnteraktif senaryo motoru, klavye yön tuşları kontrolü (`←` / `→`) ve dinamik ilerleme çubuğu (progress bar)

---

## 🎓 Eğitim Programı ve Teşekkür
Bu çalışma, **Samsung Innovation Campus** yapay zeka eğitim programı içerisindeki "Sektöre Özel Yapay Zeka Modelleri" ve "RAG Entegrasyonu" konularının pratik bir çıktısı olarak hazırlanmıştır. Projenin kurgulanmasında havalimanı yer hizmetleri ve yolcu ilişkileri operasyon süreçlerinden ilham alınmıştır.
