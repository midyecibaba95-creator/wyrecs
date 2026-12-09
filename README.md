# Wyrecs 🎮

Kaliteli Roblox oyunlarının istek platformu. Firebase Realtime Database + GitHub Pages.

## Kurulum (ilk sefer)

### 1. Firebase
1. [console.firebase.google.com](https://console.firebase.google.com) → **Proje ekle**
2. Sol menü → **Realtime Database** → **Veritabanı oluştur** → test modunda başlat
3. Veritabanı URL'ni kopyala (örn: `https://wyrecs-xxxx-default-rtdb.firebaseio.com`)
4. Bu repoda `config.js` dosyasını düzenle, `PASTE_FIREBASE_URL_HERE` yerine URL'yi yapıştır → commit

### 2. Şifreler
İlk açılışta otomatik oluşur:
- **Giriş/istek şifresi:** `wyrecs2024`
- **Admin şifresi:** `wyrecsadmin`

Admin panelinden (⚙️) istediğin zaman değiştirebilirsin.

## Özellikler
- 🔒 Şifreli giriş (animasyonlu)
- 📥 Oyun istek sistemi — kullanıcılar ister, admin onaylar
- ⚙️ Admin paneli: istek onaylama, direkt oyun ekleme, silme, şifre değiştirme
- 🎮 Roblox linkinden otomatik isim/oyuncu/kapak çekme
- 🔍 Arama + filtreler, canlı oyuncu sayıları

## Not
Firebase RTDB kuralları test modunda açıktır — site kişisel/basit kullanım içindir.
