# Fatura PDF ayıklayıcı

e-Arşiv fatura PDF'lerinden alıcı adını, adresini, telefonunu, TCKN'sini, kalemleri ve tutarları okuyup tabloya döken bir web sayfası. Tablo Excel (.xlsx) ya da CSV olarak indirilebilir veya kopyalanıp yapıştırılabilir.

## Özellikler

- Birden çok PDF'i aynı anda okur. Aynı fatura iki kez eklenirse ikincisini atlar.
- Faturadaki alanları kendisi bulur: fatura bilgileri, alıcı, satıcı, kalem tablosunun sütunları, toplamlar ve alt notlar.
- İstenmeyen sütun × ile kaldırılır, geri eklemek tek tıklamadır.
- Sütunların sırası sürükleyerek değiştirilir.
- "Fatura başına" ve "kalem başına" olmak üzere iki satır düzeni vardır.
- Kalem toplamı faturadaki toplamla tutmazsa uyarı verir.

## Gizlilik

PDF'ler sunucuya yüklenmez, okuma kullanıcının tarayıcısında yapılır. Sayfa yalnızca sütun seçimini ve sırasını tarayıcıda saklar, fatura verisini saklamaz.

## Sınırlar

- Ayrıştırıcı standart e-Arşiv düzenine göre yazıldı (Sayın bloğu, sağda fatura bilgileri, kalem tablosu, toplamlar). Farklı düzendeki faturalarda bazı alanlar eksik gelebilir.
- Taranmış (resim olarak kaydedilmiş) PDF'lerde metin olmadığı için okuma yapılamaz.

## Yayınlama

Sunucu gerekmez. Bu klasördeki dosyaları bir GitHub deposuna yükleyip GitHub Pages'i açmak yeterlidir.

## Lisans

PDF okuma için Mozilla'nın [PDF.js](https://github.com/mozilla/pdf.js) kütüphanesi (`pdf.min.js`, `pdf.worker.min.js`) kullanılır. PDF.js, Apache 2.0 lisansıyla dağıtılır, lisans metni `LICENSE-pdfjs.txt` dosyasındadır.
