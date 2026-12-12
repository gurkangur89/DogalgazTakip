# Doğalgaz Takip

GitHub Pages üzerinde yayınlanabilen sade web uygulaması.

- Fatura ve sayaç kaydı
- Tek tek kayıt düzenleme ve silme
- Aylık limit takibi
- Son 6 ay tüketim ve ödeme özeti

Veriler tarayıcının yerel depolamasında (`dogalgazTakip_v1`) saklanır. Güncelleme öncesi uygulamadaki JSON yedekleme özelliğini kullanmanız önerilir.

Aylık tüketimde aynı döneme ait fatura tüketimi ile sayaç farkının üst üste eklenmesini önlemek için, ilgili ayda sayaç okuması varsa aylık toplam sayaç okumaları arasındaki farklardan hesaplanır. O ay sayaç okuması yoksa fatura tüketimi kullanılır.
