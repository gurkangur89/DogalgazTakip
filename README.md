# Doğalgaz Takip – Ana ekrana eklenebilir uygulama (PWA)

Bu proje Android ve iPhone'da tarayıcıdan açılıp ana ekrana eklenebilen bir PWA'dır. App Store veya Google Play hesabı gerektirmez.

## GitHub Pages ile yayınlama
1. Bu klasörün **içindeki tüm dosyaları** GitHub deposunun kök dizinine yükleyin.
2. Repository → **Settings → Pages** bölümüne gidin.
3. **Deploy from a branch** seçin; Branch: `main`, Folder: `/(root)` seçip Save'e basın.
4. GitHub'ın verdiği `https://kullanici.github.io/repo/` adresini açın.

## Telefona yükleme
- **Android:** Chrome'da siteyi açın → menü → “Uygulamayı yükle” veya “Ana ekrana ekle”.
- **iPhone:** Safari'de siteyi açın → Paylaş → “Ana Ekrana Ekle”.

## Veri saklama
Kayıtlar cihazdaki tarayıcı depolamasında tutulur. Bu nedenle cihazlar arasında otomatik senkronizasyon yoktur. Tarayıcı verilerini temizlemek kayıtları silebilir; Geçmiş bölümünden JSON yedeği alın. Çevrimdışı açılış için service worker önbelleği kullanılır.

## Dosyalar
- `index.html`: uygulama
- `manifest.webmanifest`: ana ekran uygulama tanımı
- `sw.js`: çevrimdışı önbellek
- `icons/`: uygulama simgeleri
