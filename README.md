# 🔐 Şifre Laboratuvarı - KİT

> Klasik kriptanaliz, gerçek AES-256 şifreleme, özet/HMAC ve yüksek hızlı parola üretimi.
> Tamamen tarayıcıda çalışır, hiçbir veri sunucuya gönderilmez.

**Canlı Demo:** `https://kullaniciadin.github.io/sifre-laboratuvari/`

---

## ✨ Özellikler

### 01 - Klasik Şifre Çözücü
- **Sezar, Vigenère, Rail Fence, Atbash, ROT13**
- Anahtarlı şifrele / çöz
- Anahtarsız **Brute-Force**: Sezar için 26 kaydırmanın tamamını dener
- **Frekans Analizi:** Türkçe ve İngilizce harf frekansına göre en olası sonucu bulur
- **Index of Coincidence (IC):** Vigenère anahtar uzunluğunu tahmin eder

### 02 - AES-256 Çözücü
- Gerçek **Web Crypto API (SubtleCrypto)** ile çalışır
- **AES-256-GCM** ve **AES-256-CBC** desteği
- Ham anahtar (64 hex = 256 bit) veya **Parola + PBKDF2 (210.000 iterasyon)** ile anahtar türetme
- Demo üretici ile tek tıkla test verisi oluşturma

### 03 - Parola Üreteci
- `crypto.getRandomValues` ile **CSPRNG** kullanır
- Saniyede ~1200 parola üretimi
- Karakter dizisi veya **Diceware tarzı geçiş parolası**
- Entropi hesabı, anlık hız ve süre göstergesi

### 04 - Özet & HMAC
- **SHA-256 / SHA-384 / SHA-512 / SHA-1**
- Anahtar girilirse **HMAC** hesaplar
- Dosya bütünlüğü ve mesaj doğrulama için ideal

---

## 🚀 Kullanım

1. Bu repoyu indir veya `index.html` dosyasını aç
2. İnternet gerekmez, çift tıklayıp tarayıcıda çalıştır
3. GitHub Pages ile yayınlamak için:
   - Repo > **Settings > Pages > Branch: main > Save**

Hiçbir kurulum, hiçbir sunucu gerekmez.

## 🧪 Örnek

**Şifreli Metin:**
