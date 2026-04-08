# 📖 TextLens — OCR & AI Analiz

> **Görsellerdeki metinleri tanın, AI ile analiz edin, kolayca indirin!**

---

## 🎯 Proje Amacı

**TextLens**, modern ve güçlü bir web uygulamasıdır. Resimlerden metin çıkarmak (OCR), metin analizi yapıp indirmek için tasarlanmıştır. Tamamen ücretsiz ve offline da çalışabilen kısımları vardır.

### Temel Özellikleri:
- 📷 **Resimden Metin Çıkarma (OCR)** - 13+ dil desteği
- 🖍️ **Gelişmiş Kırpma Araçları** - Istenilen bölgeyi seçerek OCR yapın
- ✦ **AI Analiziş İşlemleri** - Özetleme, Çeviri, Derin Analiz, Soru-Cevap
- 💾 **Çok Formatlı İndirme** - TXT, PDF, Word dosyalarına dönüştür
- 🌐 **Çok Dilli Arayüz** - Türkçe ve İngilizce desteği
- 🚀 **Gerçek Zamanlı İşlem** - Progress göstergeleri ve durum bildirimleri

---

## 🛠️ Kullanılan Teknolojiler

### Frontend Kütüphaneleri:

| Kütüphane | Amaç | URL |
|-----------|------|-----|
| **Tesseract.js** | OCR (Metin Tanımlaması) | https://cdn.jsdelivr.net/npm/tesseract.js@5.1.0 |
| **HTML2PDF** | Metni PDF'e Dönüştürme | https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1 |
| **Docx** | Word Dosyası Oluşturma | https://unpkg.com/docx@7.1.0/build/index.js |
| **jsPDF** | PDF İyileştirmeler | https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1 |



### API Hizmetleri:

| Hizmet | API | Amaç |
|--------|-----|------|
| **Groq** | https://api.groq.com/openai/v1/chat/completions | AI Analiz Modelleri |

---

## 📋 İş Akışı (Workflow)

```
┌─────────────────┐
│  1️⃣ ADIM 1:     │
│  Görsel Yükle   │ ← Resim seç veya sürükle
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  2️⃣ ADIM 2:     │
│  Kırp & OCR     │ ← Bölge seçip metin çıkar
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  3️⃣ ADIM 3:     │
│  Metni Düzenle  │ ← OCR çıktısını düzenle/kopyala
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  4️⃣ ADIM 4:     │
│  AI Analiz      │ ← Özetleme, çeviri, analiz
└─────────────────┘
```

---

## ⚙️ Temel Özellikler & Fonksiyonlar

### 1️⃣ **Görsel Yükleme ve Kırpma**

#### Desteklenen Formatlar:
- JPG / JPEG
- PNG
- WEBP
- GIF

#### Fonksiyonlar:
```javascript
handleFile(file)        // Dosya yükleme ve işleme
initCanvas(img)         // Canvas'ı resim ile başlat
redrawCanvas()          // Canvas'ı yeniden çiz
setupCropEvents(canvas) // Kırpma olaylarını başlat
clearCrop()             // Kırpmayı temizle
resetImage()            // Yeni resim yükle
```

**Kırpma Nasıl Çalışır:**
1. Resim yüklendikten sonra canvas'ta görüntülenir
2. Mouse ile tıklayıp sürükleyerek alan seçilir
3. Seçilen alan turuncu çerçeve ile gösterilir
4. OCR sadece bu alan üzerinde çalışır
5. "Kırpmayı Temizle" ile seçimi sıfırlayabilirsiniz

---

### 2️⃣ **OCR (Tesseract.js)**

#### Desteklenen Diller (13+):
- 🇹🇷 Türkçe (tur)
- 🇬🇧 İngilizce (eng)
- 🇩🇪 Almanca (deu)
- 🇫🇷 Fransızca (fra)
- 🇪🇸 İspanyolca (spa)
- 🇮🇹 İtalyanca (ita)
- 🇵🇹 Portekizce (por)
- 🇷🇺 Rusça (rus)
- 🇸🇦 Arapça (ara)
- 🇨🇳 Çince Basitleş. (chi_sim)
- 🇯🇵 Japonca (jpn)
- 🇰🇷 Korece (kor)

#### İşlem Adımları:
```javascript
async function runOCR()
  1. Kırpılı veya tam resim seç
  2. Tesseract Worker oluştur
  3. Seçilen dili yükle (ağ gerekli)
  4. Metin tanıması yap (GPU hızlı)
  5. İyileştirme (optional AI)
  6. Sonuç arayüze yazdır
  7. Doğruluk yüzdesini göster
```

#### Progress Göstergeleri:
- **5%** - API başlatılıyor
- **10%** - Dil paketi yükleniyor
- **80%** - Metin tanınıyor
- **90%** - AI iyileştirmesi

#### Doğruluk Skoru (Confidence):
Tesseract'ın çıkardığı metne ne kadar güvendiğini gösterir (0-100%).

---

### 3️⃣ **Metin Yönetimi**

#### Arayüz İşlemleri:

| Düğme | İşiv | Kod |
|-------|------|-----|
| **⎘ Kopyala** | Panoya kopyala | `copyText()` |
| **↓ İndir** | Dosya indir (TXT/PDF/Word) | `downloadAs(format)` |
| **✕ Temizle** | Metni temizle | `clearOutput()` |

#### İndirme Formatları:

```markdown
┌─────────────────────────────────────────┐
│          İNDİRME SEÇENEKLERİ           │
├─────────────────────────────────────────┤
│ 📄 TXT  → Sade Metin Dosyası (.txt)    │
│ 📕 PDF  → Biçimlenmiş Belge (.pdf)     │
│ 📗 Word → Microsoft Word Dosyası (.docx)│
└─────────────────────────────────────────┘
```

**PDF İndirme Tekniği:**
- html2pdf kütüphanesi kullanılır
- Otomatik A4 sayfaya uyarlar
- Siyah metin, beyaz arka plan garantili
- Çoklu sayfa desteği

**Word İndirme Tekniği:**
- Docx kütüphanesi kullanılır
- ASCII-compatible formatı
- Arial font, 12pt boyut

---

### 4️⃣ **AI Analiz (Groq API)**

#### 📌 API Anahtarı Nereden Alınır?

**1. Groq Console'u Açın:**
   - Web tarayıcısında açın: https://console.groq.com/
   - Google/GitHub hesabı ile giriş yapın (ücretsiz)
   - Eğer Google Hesabı kullanmak istemiyorsanız groq şuanda tempmail(geçici mail'den hesap olusturmaya izin veriyor) https://10minemail.com/en/ (Başka model ekleyip buradaki modelleride kullanabilirsiniz,kota doldugunda tekrar bir apikey alarak tamamen ucretsiz bir sekilde yararlanabilirsiniz https://console.groq.com/settings/limits )

**2. API Anahtarı Oluşturun:**
   ```
   Dashboard → API Keys → Create New API Key
   ```

**3. Anahtarı Kopyalayın:**
   ```
   Oluşturulan key'i (gk_...) kopyalayın
   ```

**4. Uygulamaya Ekleyin:**
   - TextLens uygulamasında "AI Analiz" bölümüne gidin
   - "Groq API Anahtarı" alanına yapıştırın
   - "Kaydet" düğmesine tıklayın
   - Tarayıcı localStorage'a otomatik kaydeder

---

#### AI Görevleri:

### 📄 **1. Özetleme (Summarize)**

**Model:** `groq/compound-mini`
**Token Limiti:** Günlük sınırsız
**Maksimum Token:** 300

**Çalışması:**
```
Giriş Metni
    ↓
Üç Cümlede Özet Yap:
  1. Başlangıç durumu
  2. Kırılma noktası
  3. Sonuç
    ↓
Kısa ve Öz Sonuç
```

**Örnek:**
```
GİRİŞ:
"Ahmet sabah saat 6'da uyandı. Dişlerini fırçaladı, duş aldı. 
Kahvaltı yaptıktan sonra işe gitti..."

ÖZET:
(1) Ahmet sabah rutin uyandı. (2) Hazırlık yapıp işe gidecek. 
(3) Günlük rutin başladı.
```

---

### 🌐 **2. Çeviri (Translate)**

**Model:** `groq/compound`
**Token Limiti:** Günlük sınırsız
**Desteklenen Diller:**
- Türkçe (tr)
- İngilizce (en)
- Almanca (de)
- Fransızca (fr)
- İspanyolca (es)
- İtalyanca (it)
- Arapça (ar)

**Temperature:** 0.1 (çok düşük - sapma yok)

**Çalışması:**
```
Türkçe Metin
    ↓
Groq Professional Translator
    ↓
Hedef Dile Çevri
```

**Örnek:**
```
GİRİŞ (Türkçe): "Merhaba, nasılsın?"
ÇIKTI (English): "Hello, how are you?"
```

---

### 🔍 **3. Derin Analiz (Analyze)**

**Model:** `groq/compound`
**Temperature:** 0.2 (kontrollü)
**Max Tokens:** 800

**Analiz Eder:**
- Olay örgüsü
- Ana temalar
- Literatür unsurları
- Yazış tarzı
- Bağlam ve anlam

**Örnek:**
```
GİRİŞ: "Büyük Gatsby" özeti
ÇIKTI: "Hikaye 1920'ler New York'ta geçer. 
Jay Gatsby'nin Daisy'yi kazanma çabası ana temadır..."
```

---

### 💬 **4. Soru-Cevap (Q&A)**

**Model:** `groq/compound`
**Temperature:** 0.2 (doğru cevap)
**Max Tokens:** 800

**Çalışması:**
```
Metin + Kullanıcı Sorusu
    ↓
Metin İçinde Arama
    ↓
Kısa ve Doğru Cevap
```

**Örnek:**
```
METIN: "Paris, Fransa'nın başkenti olup 2.2 milyon 
insanla yaşanır. Seine nehri şehri böler."

SORU: "Paris kaç milyon insanla yaşanır?"
CEVAP: "Paris etwa 2.2 milyon insanla yaşanır."
```

---

#### AI Model Detayları:

| Model | Amaç | Max Output | Hız | Akıllılık |
|-------|------|-----------|------|-----------|
| **groq/compound-mini** | Hızlı, basit işler | 300 token | ⚡⚡⚡ | ⭐⭐⭐ |
| **groq/compound** | Derin analiz, çeviri | 800 token | ⚡⚡ | ⭐⭐⭐⭐⭐ |
| **llama-3.1-8b-instant** | Speedy bot görevleri | - | ⚡⚡⚡⚡ | ⭐⭐⭐ |

---

## 🚀 Hızlı Başlangıç

### Adım 1: Sayfayı Açın
```
Tarayıcıda ocr-ai-app.html dosyasını açın
```

### Adım 2: Resim Yükleyin
```
1. Drop zone'a tıklayın VEYA
2. Resim sürükle-bırak yapın
3. JPG, PNG, WEBP, GIF desteklenir
```

### Adım 3: OCR Çalıştırın
```
1. Dil seçin (Türkçe önerilen)
2. İsteğe bağlı: Resmi kırpın
3. "▶ Metni Çıkar" düğmesine tıklayın
4. Progress izleyin
```

### Adım 4: Metni Düzenleyin
```
1. OCR çıktısı textarea'da görüntülenir
2. İstediğiniz gibi düzenleyin
3. "⎘ Kopyala" veya "↓ İndir" yapın
```

### Adım 5: AI Analiz (Opsiyonel)
```
1. Groq API Anahtarı girin (groq.com/api)
2. "Kaydet" düğmesine tıklayın
3. Görev seçin: Özetleme / Analiz / Çeviri / Q&A
4. "✦ AI ile Analiz Et" tıklayın
5. Sonuç görüntülenir
```

---

## 💾 Veri İlerleme (Offline/Online)

### Hangi İşler Offline Çalışır?
✅ **Offline (İnternet Yok):**
- Resim yükleme
- Resim kırpma
- Metin kopyalama
- Çoğu indirme (TXT/PDF/Word)

❌ **Online Gerekli (İnternet Lazım):**
- Tesseract dil paketi indirme (ilk defa ~45MB)
- Groq API AI analiz istekleri

### LocalStorage Kullanımı:
```javascript
// API Anahtarı kaydedilir
localStorage.setItem('hf_key')

// Tarayıcı kapatılsa bile kalır
// "👁" düğmesine tıkla → görebilirsin
```

---

## 🎨 Arayüz Detayları

### Renk Şeması (Dark Mode):
```
--bg:        #0a0a0f (Çok koyu fon)
--accent:    #6c63ff (Mor - vurgu)
--text:      #e8e8f0 (Açık metin)
--green:     #34d399 (Başarı)
--red:       #f87171 (Hata)
--amber:     #fbbf24 (İşlem sürüyor)
```

### Durum Göstergeleri:

| Gösterge | Anlamı |
|----------|--------|
| 🟤 **Hazır** | Beklemede, tıkla başla |
| 🟡 **İşleniyor** | Çalışıyor, bekle |
| 🟢 **Tamamlandı** | Başarılı, sonuç hazır |
| 🔴 **Hata** | Bir şey yanlış gitti |

### Step Göstergesi:
```
1 — 2 — 3 — 4
```
- Hangi adımdasın gösterir
- Tamamlanan adımlar yeşil

---

## 🔐 Güvenlik Notları

### API Anahtarı Güvenliği:

⚠️ **YAPMA:**
```javascript
❌ API anahtarını kodun içine yazıp GitHub'da paylaş
❌ Başkasının console'unda kendi anahtarını gir
❌ Herkese açık Wi-Fi'de önemli işlem yap
```

✅ **YAP:**
```javascript
✅ localStorage'da saklanan anahtarı düzenli değiştir
✅ Groq console'dan anahtarı devre dışı bırakabilirsin
✅ Tarayıcısında Developer Tools → Application → Clear Storage
```

---

## 🐛 Sık Karşılaşılan Sorunlar

### ❌ "Tesseract paketi yüklenmiyor"
```
Çözüm: İnternet bağlantısını kontrol et
       (Güvenlik duvarı OCR engelliyor olabilir)
```

### ❌ "OCR'da yanlış metin"
```
Çözüm: 
  1. Resim netliğini kontrol et (min. 150 DPI)
  2. Farklı dil seç
  3. Kırparak sadece text'i seç
  4. AI ile çevir/onayla
```

### ❌ "Groq API 401 Hataları"
```
Çözüm:
  1. API anahtarını kontrol et (groq.com/api)
  2. Anahtarı doğru giremediğini kontrol et
  3. Anahtarı "Kaydet" ile kaydetin
```

### ❌ "AI sonucu boş geliyor"
```
Çözüm:
  1. OCR çıktısı boş değil mi kontrol et
  2. Groq API anahtarı kaydedilmiş mi?
  3. İnternet hızı iyi mi? (2-3 saniye bekle)
```

---

## 📊 Performans İpuçları

### OCR Hızlı Yapmak İçin:
1. **Resim Boyutu:** 500x500 ile 2000x2000 arasında olsun
2. **Format:** PNG veya JPEG tercih et
3. **Netlik:** En az 100 DPI (1200x800 minimum)
4. **Dil Seçimi:** Çok dil seçme (tur+eng yeterli)

### AI Hızlı Yapmak:
1. **groq/compound-mini** (Özetleme için) → ⚡ Hızlı
2. **groq/compound** (Çeviri/Analiz) → Orta hız
3. **Max tokens:** Düşük tutmak hızlandırır

### Dosya İndirmede:
- **TXT:** Bilgisayarda hemen açılır
- **PDF:** Biçim kalırsa PDF'i tercih et
- **Word:** Editler veya dış programda açmak için

---

## 🌟 Gelecek Özellikler?

Eklenebilecek şeyler:
- [ ] Toplu resim işleme (Batch OCR)
- [ ] Veri tabanı ile geçmiş metinler
- [ ] Kendi başlı model kullanma (LocalAI)
- [ ] Video'dan metin çıkarma
- [ ] Tablo tanıması ve Excel dönüştürme
- [ ] Imza doğrulama
- [ ] Daha fazla AI modeli

---

## 📞 İletişim & Yardım

### Debuglama İçin Console Açın:
```javascript
F12 → Console Sekmesi
// Hataları burada görebilirsin
```

### Groq API Problemi İçin:
- Sitesi: https://www.groq.com/
- Doklara: https://console.groq.com/docs/
- Discord: Groq Community

### Tesseract Problemi İçin:
- GitHub: tesseract-ocr/tesseract
- Wiki: Dil sorunları ve çözümleri

---

## 📄 Lisans & Teşekkürler

### Kütüphaneler:
- **Tesseract.js** - Apache 2.0 License
- **html2pdf.js** - MIT License
- **docx** - MIT License

### Bilgiler:
Tüm dokümantasyon Türkçe yazılmıştır.

---

## 🎓 Teknik Bilgisi Olmayan Kullanıcılar İçin:

### 1️⃣ **Ne İş Yapar Bu?**
> Telefonla bir defter fotoğrafı çekip, o yazıları metne dönüştürüyor. Sonra o metni düzenleyip, özeti üretip, başka dile çevirebiliyor.

### 2️⃣ **Nerden Başlamalı?**
> Sayfayı açıp, bir resim seç. "Metni Çıkar"a tıkla. Metin gelecek. Sonra istersen "AI ile Analiz Et"e tıkla.

### 3️⃣ **Bedeli Var Mı?**
> Tesseract OCR tamamen ücretsiz. AI için Groq'tan ücretsiz hesap açabilirsin.

### 4️⃣ **İnternet Lazım Mı?**
> Bazı işler offline (internet yok) olabilir. Ama AI işlemleri veya dil indirmesi için lazım.

---

**Başarılı kullanımlar dilerim! 🚀**

---

*Son Güncelleme: 2026*  
*Sürüm: 1.0 - TextLens OCR & AI*