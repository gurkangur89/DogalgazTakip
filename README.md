# Doğalgaz Takip – Web sitesi

Bu proje, doğalgaz faturalarını, sayaç okumalarını, aylık tüketim limitlerini ve son 6 aylık tüketim/ödeme toplamlarını takip etmek için hazırlanmış sade bir web sitesidir. PWA, uygulama yükleme veya çevrimdışı çalışma gerektirmez.

## GitHub Pages ile yayınlama
1. Bu klasörün içindeki `index.html` dosyasını GitHub deposunun kök dizinine yükleyin.
2. Repository → Settings → Pages bölümünde **Deploy from a branch** seçin.
3. Branch `main`, klasör `/(root)` seçip Save'e basın.
4. Site adresi repository adına göre `https://gurkangur89.github.io/REPOSITORY-ADI/` biçiminde olur.

## Özellikler
- Fatura ve sayaç kaydı
- Tüketim ve ortalama birim maliyet hesabı
- Aylık manuel tüketim limiti
- Son 6 ay toplam tüketim ve ödenen tutar özeti
- JSON yedekleme

## Veri saklama
Kayıtlar kullanılan tarayıcının yerel depolamasında tutulur. Farklı cihazlar arasında otomatik senkronizasyon yoktur. Tarayıcı verilerini temizlemek kayıtları silebilir; Geçmiş bölümünden düzenli JSON yedeği alın.
