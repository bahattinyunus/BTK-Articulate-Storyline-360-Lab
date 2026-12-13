![BTK Articulate Storyline 360 Lab Banner](Assets/banner.png)

<div align="center">

![GitHub last commit](https://img.shields.io/github/last-commit/bahattinyunus/BTK-Articulate-Storyline-360-Lab?style=for-the-badge&color=blue)
![GitHub repo size](https://img.shields.io/github/repo-size/bahattinyunus/BTK-Articulate-Storyline-360-Lab?style=for-the-badge&color=orange)
![License](https://img.shields.io/github/license/bahattinyunus/BTK-Articulate-Storyline-360-Lab?style=for-the-badge&color=green)
![Stars](https://img.shields.io/github/stars/bahattinyunus/BTK-Articulate-Storyline-360-Lab?style=for-the-badge&color=yellow)
[![LinkedIn](https://img.shields.io/badge/Connect-LinkedIn-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/bahattinyunus/)

</div>

# 🎨 BTK Articulate Storyline 360 Lab: "Dijital Öğretim Mimarlığı"

> **"Slayt çevirmek sunumdur; karar verdirmek eğitimdir. Bizler sunum hazırlayan ofis çalışanları değil, zihinlerdeki nöronları ateşleyen dijital mimarlarız."**

---

## 🎓 Yetkinlik Ağacı (Skill Tree)

Bu laboratuvarı tamamladığınızda ulaşacağınız seviye yolculuğu:

```mermaid
graph TD
    A[👶 Çırak] -->|Arayüz & Sahneler| B(👦 Kalfa)
    B -->|Katmanlar & Tetikleyiciler| C(👨‍🔧 Usta)
    C -->|Değişkenler & Logic| D(🧙 Büyücü)
    D -->|JavaScript & API| E[👑 Mimar]
    
    style A fill:#f9f,stroke:#333,stroke-width:2px
    style B fill:#bbf,stroke:#333,stroke-width:2px
    style C fill:#bfb,stroke:#333,stroke-width:2px
    style D fill:#fbf,stroke:#333,stroke-width:4px
    style E fill:#gold,stroke:#333,stroke-width:4px,color:black
```

---

## 🧐 Nedir Bu Articulate Storyline 360?

Basitçe anlatmak gerekirse: **PowerPoint görünümlü bir Yazılım Geliştirme Stüdyosu.**

PowerPoint ile sunum yaparsınız ve sadece *izletirsiniz*. Storyline ile ise **interaktif yazılım** üretirsiniz ve *kullandırırsınız*. Ürettiğiniz çıktı bir video veya slayt dosyası değil, tarayıcıda çalışan (HTML5) web tabanlı bir uygulamadır.

### Neler Yapabilirsiniz?
- **Simülasyonlar:** Bir ATM cihazını veya şirket yazılımını birebir kopyalayıp kullanıcının denemesini sağlayabilirsiniz.
- **Oyunlaştırma (Gamification):** Puanlı, seviyeli, rozetli eğitim oyunları.
- **Dallanan Senaryolar:** Kullanıcının seçimine göre filmin sonunun değiştiği interaktif hikayeler (Black Mirror: Bandersnatch gibi).
- **Sınavlar:** Rastgele soru çeken, detaylı rapor veren profesyonel testler.

---

## 🧰 Gerekli Yetkinlikler (Prerequisites)

Bu laboratuvara başlamadan önce çantanızda neler olmalı?

### 1. Microsoft Office (PowerPoint) Bilgisi Gerekli mi?
**KESİNLİKLE EVET.**
- Storyline'ın arayüzü, Microsoft Office şeridini (Ribbon) taklit eder.
- Eğer iyi bir PowerPoint kullanıcısıysanız (Hizalama, Gruplama, Animasyon panellerini kullanabiliyorsanız), Storyline'a **1-0 önde başlarsınız.**
- **Ancak Dikkat:** PowerPoint bilmek, *aracı* kullanmanızı sağlar; *eğitim tasarlamanızı* sağlamaz.

### 2. Algoritmik Düşünme (Logic)
- En önemli yetkinlik budur. "Kod yazmayı" bilmenize gerek yok ama "Kodlama Mantığını" bilmelisiniz.
- *"Eğer kullanıcı bu butona basarsa VE puanı 50'den düşükse, O ZAMAN hata mesajını göster"* cümlesini kurabiliyorsanız, bu işi yaparsınız.

### 3. Görsel Göz (Visual Design)
- Storyline size boş bir tuval (White Canvas) verir. O tuvali doldururken renk uyumu, boşluk kullanımı (Whitespace) ve tipografi bilginiz projenin kalitesini belirler.

---

## 🏗️ Proje Mimarisi ve Dizin Yapısı

Bu laboratuvar, rastgele dosyaların atıldığı bir depo değil, yaşayan bir organizmadır. Her modül, kendi içinde **Teori**, **Pratik** ve **Kalite Kontrol** süreçlerini barındırır.

```text
BTK-Articulate-Storyline-360-Lab/
├── 📂 01_Giris_ve_Arayuz/          # Kokpit ve Temel Ayarlar
│   ├── 📜 README.md                # Teknik Rehber ve Teori
│   ├── 🎬 SENARYO.md               # Uygulama Projesi (Spec Sheet)
│   └── ✅ KONTROL_LISTESI.md       # Kalite Kontrol (QA) Checklist
│
├── 📂 02_Sahne_ve_Katmanlar/       # Bilgi Mimarisi ve Derinlik
│   ├── 📜 README.md                # Katman (Layer) Mantığı
│   ├── 🎬 SENARYO.md               # Banka ATM Simülasyonu
│   └── ✅ KONTROL_LISTESI.md       # Etkileşim Kontrol Listesi
│
├── 📂 03_Multimedya_Icerik/        # Video, Ses ve Web Objeleri
│   ├── 📜 README.md                # Medya Entegrasyonu
│   ├── 🎬 SENARYO.md               # İnteraktif Video Kurgusu
│   └── ✅ KONTROL_LISTESI.md       # Medya Optimizasyon Listesi
│
├── 📂 04_Tetikleyiciler_.../       # Logic, Variables ve Gamification
│   ├── 📜 README.md                # Algoritma Kurulumu
│   ├── 🎬 SENARYO.md               # Satış İkna RPG Oyunu
│   └── ✅ KONTROL_LISTESI.md       # Mantık ve Debug Kontrolü
│
├── 📂 05_Quiz_ve_Sinavlar/         # Ölçme ve Değerlendirme
│   ├── 📜 README.md                # Soru Bankaları ve LMS
│   ├── 🎬 SENARYO.md               # Adaptif Sınav Sistemi
│   └── ✅ KONTROL_LISTESI.md       # LMS Raporlama Kontrolü
│
├── 📂 06_JavaScript_ve_Advanced/   # 🧨 Karanlık Sanatlar (Pro Level)
│   ├── 📜 README.md                # JS, Variables, LocalStorage
│   ├── 🎬 SENARYO.md               # Sertifika ve Veri Sistemi
│   └── ✅ KONTROL_LISTESI.md       # Debugging Checklist
│
├── 📂 Assets/                      # Ortak Görsel Materyaller
├── 📄 KARIYER_YOLCULUGU.md         # 💼 İş Bulma ve Portfolyo Rehberi
└── 📄 README.md                    # (Şu an okuduğunuz Manifesto)
```

---

## 🧠 Felsefe: "Slayt Yapma, Yazılım Geliştir"

Eğer Articulate Storyline’ı sadece PowerPoint’in "biraz daha yetenekli abisi" olarak görüyorsanız, elinizdeki nükleer güçle sadece fındık kırmaya çalışıyorsunuz demektir ve bu aracın gerçek potansiyelinin ancak %10’unu kullanıyorsunuzdur. Storyline, arayüzü slayt tabanlı gibi görünse de, özünde son derece güçlü bir olay tabanlı (event-driven) **Görsel Programlama Aracıdır.**

Bir Storyline projesine başlarken kendinize sormanız gereken soru, geleneksel bir sunum hazırlayıcısı gibi "Bu slayta hangi metni veya resmi koyacağım?" olmamalıdır. Bunun yerine, bir yazılım mimarı gibi düşünmeli ve **"Kullanıcı bu ekranda ne tür bir deneyim yaşayacak, hangi kararları verecek ve sistem bu kararları eğitimin ilerleyen aşamalarında kullanmak üzere hafızasında nasıl tutacak?"** diye sormalısınız.

### Storyline'ın 4 Mahşer Atlısı

Gerçek bir Articulate Storyline uzmanı ("Developer") olmak istiyorsanız, düşünme yapınızı ve projeye yaklaşımınızı şu 4 temel yapı taşı üzerine inşa etmelisiniz. Bu dörtlü, interaktif tasarımın DNA'sını oluşturur:

#### 1. States (Durumlar): "Nesnelerin Canlı Hafızası"
Storyline evrenindeki her nesnenin (bir buton, bir resim, bir karakter veya basit bir şekil) bir ruh hali, bir kimliği ve yaşayan bir hafızası vardır. Nesneler statik pikseller değildir; tepki verirler.
- **Normal:** Nesnenin sahneye ilk çıktığı, henüz kimsenin dokunmadığı nötr başlangıç halidir.
- **Hover:** Kullanıcı fare imlecini üzerine getirdiğinde nesnenin verdiği "Ben buradayım ve aktiğim" sinyalidir.
- **Selected:** Kullanıcı tıkladığında nesnenin aldığı durumdur. Bunu bir elektrik anahtarı (Switch) gibi düşünün; açık veya kapalı.
- **Visited:** Kullanıcı bu etkileşimi tamamlayıp ayrıldığında nesnenin aldığı "Burası tamamlandı" halidir.

#### 2. Layers (Katmanlar): "Derinlik ve Odak Boyutu"
Acemi tasarımcı, anlatacağı her yeni bilgi parçası veya her yeni konu başlığı için yeni bir slayt (Scene/Slide) açma hatasına düşer. Usta tasarımcı ise aynı sahnede kalarak derinleşmeyi tercih eder.
- Bir butona basıldığında açılan ek bilgi penceresi (pop-up), kullanıcıyı bağlamdan koparan yeni bir sayfa değil, mevcut sayfanın üzerine açılan şeffaf bir **Katman (Layer)** olmalıdır.
- *Pro Tip:* Katman özelliklerinden "Prevent user from clicking on the base layer" seçeneği, kullanıcının o an sadece o bilgiye odaklanmasını garanti eder.

#### 3. Triggers (Tetikleyiciler): "Mantık Döngüsü (If-This-Then-That)"
Burası işin renginin değiştiği yerdir; Storyline'ın kodlama (scripting) kısmıdır. Bir eylemin gerçekleşmesi için 3 temel bileşene mutlak ihtiyaç vardır:
- **WHAT (Ne olacak?):** Eylemin sonucu nedir? (Bir sonraki slayta git, bir katmanı göster...)
- **WHEN (Ne zaman?):** Bu eylem ne zaman tetiklenecek? (Kullanıcı tıkladığında, zaman çizelgesi başladığında...)
- **WHO (Kime/Neye?):** Bu eylem kimin üzerinde veya hangi koşulda gerçekleşecek?
*Mantık Örneği:* "Kullanıcı 'İleri' butonuna tıkladığında, **EĞER** 'ToplamPuan' değişkeni 50'den büyükse, 'Tebrikler' katmanını göster."

#### 4. Variables (Değişkenler): "Sistemin Beyni ve Hafızası"
Slaytlar arasında bilgi taşımanın, kullanıcının yaptıklarını hatırlamanın ve eğitimi kişiselleştirmenin tek yolu değişkenlerdir.
- **Text Variables (Metin):** Kullanıcının adını eğitimin başında alıp sertifikada kullanmak için.
- **Number Variables (Sayı):** Skor tutmak, sayaç çalıştırmak için.
- **True/False (Boolean):** Modül tamamlandı mı? Video izlendi mi? Sorularının evet/hayır cevabı.

---

## 🛠️ Temiz Kod (Clean Storyline) Prensipleri

Profesyonel yazılım geliştirmede kabul görmüş "Clean Code" prensipleri, Storyline projeleri için de harfiyen geçerlidir.

### 1. İsimlendirme: Kaosu Yönetmek
- **YANLIŞ:** `Button 1`, `Oval 3`, `Layer 2`, `Group 55`
- **DOĞRU:** `btn_Submit` (Gönder butonu), `img_Avatar_Happy` (Mutlu Avatar resmi), `layer_Feedback_Correct` (Doğru Yanıt Katmanı).

### 2. Master Slides = CSS
- Genel tasarımı, arka plan görsellerini, kurumsal renkleri ve tüm slaytlarda ortak olan butonları Master Slide üzerinde inşa edin.
- Müşteri veya yönetici "Logoyu sağa alalım" dediğinde, 50 slaytı tek tek gezmek yerine, sadece 1 Master Slide'ı değiştirirsiniz.

---

## 🗺️ Müfredat ve Uygulama Haritası

Bu laboratuvar, yukarıdaki felsefeyi pratiğe dökmek için tasarlanmıştır.

| Klasör | Konsept | Kazanım |
| :--- | :--- | :--- |
| **01_Giris_ve_Arayuz** | Sahne Kurulumu | Sahne (Scene) ve Slayt farkını anlamak. |
| **02_Sahne_ve_Katmanlar** | Bilgi Mimarisi | Tek bir slaytta 5 sayfalık içerik sunmak (Layers). |
| **03_Multimedya_Icerik** | Medya Entegrasyonu | Video trigger'ları (Video bittiğinde buton çıksın). |
| **04_Tetikleyiciler_ve_Degiskenler** | İleri Mantık | Gamification temelleri, skor tutma. |
| **05_Quiz_ve_Sinavlar** | Ölçme Değerlendirme | Sonuç ekranı (Result Slide) manipülasyonu. |
| **06_JavaScript_ve_Advanced** | **Developer Skills** | Tarayıcı ile konuşmak, sertifika yazdırmak, veri saklamak. |
| **07_Erisilebilirlik_ve_UX** | **Architect Skills** | WCAG standartları, ekran okuyucu uyumu. |
| **YAPAY_ZEKA_ARSIVI** | **AI Entegrasyonu** | ChatGPT promptları ile senaryo yazımı. |
| **PROJE_YONETIMI** | **Project Management** | Büyük ölçekli projeleri yönetmek. |
| **KARIYER_YOLCULUGU** | **Kariyer Stratejisi** | Portfolyo hazırlama, mülakat tüyoları ve freelance iş bulma. |

---

## 📚 E-Learning Sözlüğü (Glossary)

Sektörde hayatta kalmak için bu terimleri bilmeniz gerekir:

| Terim | Açıklama |
| :--- | :--- |
| **LMS (Learning Management System)** | Eğitimi, kullanıcıları ve raporları yöneten devasa sunucu yazılımı (Örn: Moodle, Canvas, SAP). |
| **SCORM (Sharable Content Object Reference Model)** | Storyline ile LMS'in konuştuğu ortak dil. "Paketleme" standardıdır. |
| **xAPI (Tin Can API)** | SCORM'un modern torunu. Sadece "Bitirdi/Bitirmedi" değil, "Videoyu durdurdu", "Fareyi gezdirdi" gibi her adımı takip eder. |
| **Section 508 / WCAG** | Erişilebilirlik standartları. Görme veya işitme engelli kullanıcılar için tasarım yapma zorunluluğu. |
| **Branching Scenario** | Kullanıcının seçimlerine göre hikayenin değiştiği, "Dallanan" senaryo yapısı. |
| **Gamification** | Oyun mekaniklerinin (Puan, Rozet, Lider Tablosu) eğitimde kullanılması. |

---

## 🚑 Acil Durum Müdahale (Troubleshooting)

Storyline bazen inatçı olabilir. İşte sahadan kurtarıcı reçeteler:

### 1. Dosya Bozulması (Corruption)
Storyline dosyaları büyüktür ve hassastır.
- **Kural:** Asla ama asla `.story` dosyasını USB Bellek, Dropbox, OneDrive veya Ağ Sürücüsü (Network Drive) üzerinde çalışmayın. Dosyayı **Masaüstüne (Local C:)** kopyalayın, orada çalışın, işiniz bitince yedekleyin. Aksi takdirde dosyanız bozulur (Corrupt) ve açılmaz.

### 2. Video Senkron Kayması
Preview'da her şey düzgün ama Publish edince ses önden gidiyor?
- **Çözüm:** `File > Save` yapıp Storyline'ı tamamen kapatıp açın. Önbellek (Cache) temizliği yapın. Tarayıcıyı değiştirin (Chrome en stabil olanıdır).

### 3. Kayıp Fontlar
Başka bilgisayarda açtığınızda yazılar kaydı mı?
- **Çözüm:** Kullandığınız fontun o bilgisayarda yüklü olduğundan emin olun.
- **Çözüm 2:** Publish ayarlarında "Modern Text Rendering" özelliğini kontrol edin.

---

## � Gerçek Dünya Sistem Gereksinimleri

Articulate'in resmi sitesinde yazanlar minimumdur. Ancak sahada (savaş alanında) o özellikler yetmez. İşte bir "Developer" için önerilenler:

| Donanım | Resmi Minimum | **Önerilen (Metal Yaka)** | Neden? |
| :--- | :--- | :--- | :--- |
| **İşlemci (CPU)** | 2.0 GHz | **Apple M1/M2** veya **Intel i7+** | Önizleme (Preview) yaparken render hızı için. |
| **RAM** | 4 GB | **16 GB+** | Chrome + Storyline + Photoshop açıkken bilgisayarın donmaması için. |
| **Disk** | 1 GB | **SSD (M.2 NVMe)** | Proje dosyaları büyüktür (500MB+). HDD ile çalışmak ömür törpüsüdür. |
| **Ekran** | 1280x800 | **Çift Monitör** | Biri Storyline (Tuval), diğeri Tetikleyici Paneli ve Tarayıcı için. |

> **Mac Kullanıcıları İçin Not:** Storyline sadece **Windows**'ta çalışır. Mac kullanıyorsanız *Parallels Desktop* veya *VMware* kurmanız şarttır. Ve evet, M1/M2 çiplerde Parallels ile harika çalışır.

---

## ❓ Sıkça Sorulan Sorular (SSS)

**S: Bu repo BTK Akademi'nin resmi reposu mu?**
C: Hayır. Bu repo, BTK Akademi eğitimini takip eden ve kendsini geliştirmek isteyenler için **Bahattin Yunus Çetin** tarafından hazırlanmış, genişletilmiş bir "Laboratuvar" çalışmasıdır.

**S: Storyline lisansım yok, ne yapabilirim?**
C: Articulate sitesinden 30 günlük tam sürüm deneme (Trial) hesabı açabilirsiniz. Bu süre, bu repodaki tüm laboratuvarları bitirmek için yeterlidir.

**S: Kod bilmeden 06. Modülü yapabilir miyim?**
C: Evet. `JS_KOD_BANKASI.md` dosyasındaki kodları kopyalayıp yapıştırarak başlayabilirsiniz. Zamanla mantığını anlayacaksınız.

---

## 🤝 Katkıda Bulunma (Contribution)

Bu repo yaşayan bir kaynaktır. Eğer siz de yeni bir "Bug" bulursanız veya "Şunu şöyle yapsak daha iyi" derseniz:
1.  Bu repoyu **Fork** edin.
2.  Kendi dalınızda (Branch) geliştirmeyi yapın.
3.  Bana **Pull Request (PR)** gönderin.
4.  Katkınız "Contributors" listesine eklensin.

---

1.  **İncelemeye Başla:** Bu repoyu hemen sağ üstteki [Download](https://github.com/bahattinyunus/BTK-Articulate-Storyline-360-Lab/archive/refs/heads/main.zip) butonundan indirin.
2.  **Dosyaları Analiz Et:** Klasörlerdeki `.story` projelerini açın.
3.  **Tersine Mühendislik:** Bir buton çalışıyorsa, "Neden çalışıyor?" diye sorun ve Trigger panelini okuyun.

> **Unutmayın:** Araçlar ve versiyonlar değişir, prensipler kalır.

---

<div align="center">

## 👨‍💻 Hazırlayan ve Küratör

**Bahattin Yunus Çetin**  
*IT Architect & Digital Learning Strategist*

📍 **Lokasyon:** Şereflikoçhisar | 🎓 **Eğitim:** Trabzon Of (Üniversite Öğrencisi)

*"Bilgiyi teknolojiyle ilmek ilmek işleyen, sahadan gelen, 'önce analiz sonra sentez' diyen bir mimar."*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/bahattinyunus/)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/bahattinyunus)

</div>
ਊ瀼愠楬湧∽散瑮牥㸢 㰠畳㹢敄楳湧戠⁹猼牴湯㹧牁瑡䐠湹浡捩㱳猯牴湯㹧⼼畳㹢㰊瀯ਾ

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>🎨 BTK Articulate Storyline 360 Lab: &quot;Dijital Öğretim Mimarlığı&quot; — SİSTEM TASARIMI</h3>

<p>
  <i>Disiplinler arası sistem düşüncesi ve ileri teknoloji odağında geliştirilen proje.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/BTK-Articulate-Storyline-360-Lab#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-S%C4%B0STEM%20TASARIMI-C8102E?style=for-the-badge" alt="PROJECT FOCUS: SİSTEM TASARIMI" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/BTK-Articulate-Storyline-360-Lab#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
