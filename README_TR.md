# 🪙 Morpara API Koleksiyonu

Bu repo, **Morpara** ödeme sisteminin Postman API koleksiyonunu içerir.  
Ödeme işlemleri, üye işyeri yönetimi, raporlama ve entegrasyon testleri için hazır API isteklerini kapsar.

---

## 🚀 Genel Bakış

**Morpara API Koleksiyonu**, geliştiricilerin Morpara ödeme altyapısına hızlı şekilde entegre olmasını sağlar.  
Ödeme, üye işyeri ve raporlama işlemleri için tüm uç noktaları içerir.

---

## 📁 İçerik

Dosya: `Morpara API Collection.postman_collection.json`

Koleksiyon aşağıdaki bölümleri içerir:

- 🧾 **Auth**: API anahtarlarıyla kimlik doğrulama  
- 💳 **Payment**: Ödeme başlatma, sorgulama, iptal ve iade işlemleri  
- 🏦 **Merchant**: Üye işyeri oluşturma, güncelleme ve listeleme  
- 📊 **Reports**: İşlem ve mutabakat raporlarını sorgulama  
- ⚙️ **Utilities**: Test ve sistem durumu uç noktaları  

---

## 🧠 Gereksinimler

Bu koleksiyonu kullanmak için aşağıdaki araçlara ihtiyacınız vardır:

- [Postman](https://www.postman.com/downloads/) veya [Insomnia](https://insomnia.rest/download)
- Morpara API erişim bilgileri (API Key / Secret)

---

## 🔧 Kurulum

1. Bu repository’i klonlayın veya ZIP olarak indirin:
   ```bash
   git clone https://github.com/<kullanici-adi>/morpara-api-collection.git
   ```
2. Postman uygulamasını açın.
3. **Import** butonuna tıklayın.
4. `Morpara API Collection.postman_collection.json` dosyasını seçin.
5. Gerekli environment değişkenlerini oluşturun:
   - `base_url`
   - `api_key`
   - `secret`
   - `merchant_id` (opsiyonel)

---

## 🧩 Environment Örneği

```json
{
  "base_url": "https://api.morpara.com",
  "api_key": "YOUR_API_KEY",
  "secret": "YOUR_SECRET_KEY",
  "merchant_id": "123456789"
}
```

---

## ▶️ Kullanım

1. İlgili environment’ı seçin.
2. Kimlik doğrulama isteğini önce çalıştırın.
3. Ödeme veya sorgu işlemlerini test edin.
4. Yanıtları doğrudan Postman üzerinden inceleyin.

---

## 🧾 Lisans

Bu koleksiyon yalnızca **entegrasyon ve test** amaçlı paylaşılmıştır.  
Tüm hakları **Morpara** firmasına aittir.
