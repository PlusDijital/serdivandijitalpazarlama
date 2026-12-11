KARAR: YAYINLA
BASLIK: Google Reklam Uzmanı: Kendiniz mi Yönetmeli, Uzmana mı Vermeli? (Sakarya)

- **İş türü:** yeni yazı (content/ajan/google-reklam-uzmani-kendiniz-mi-uzman-mi.json)
- **Hedef kelime ve açı:** "sakarya google reklam uzmanı" (yerel). Okur, reklamını kendisi açmış küçük işletme sahibi. Yazı üç farklı "uzman"ı ayırıyor: Google'ın uzman ekibi, Partner ajans ve serbest çalışan. Ayrıca Google sizi aradığında ne yapılacağını, Akıllı kampanyanın sınırlarını ve uzmana geçme sinyallerini anlatıyor. Fiyat yok.
- **Neden seçildi:** Kelimenin önceliği 97. Bu kelimede yalnızca plusdijital görünüyor (ortalama 11,6. sıra). Kelime notunda serdivan aday olarak geçiyor. Bu sitede son 30 günde Google Ads konulu iş yok.
- **Kardeş sitelerin durumu:**
  - plusdijital'in /sakarya-google-ads-uzmani-secimi/ yazısı rozet doğrulama, hesap erişimi ve ilk 30 gün kontrolü üzerine. Bu yazıyla çakışmıyor.
  - sakaryaseo bu kelimede 61. sırada.
  - Not: data/yerel.json bu kelime için ek yazı önermiyordu. Plan farklı bir açı seçti, denetçi de açı çakışması bulmadı.
- **Rakip özeti:** Arama sonuçlarında iş ilanları, Armut ve Google'ın kendi sayfaları var. Sakarya'ya özel bir bilgi sayfası yok, "uzman" rollerini ayıran Türkçe bir kaynak da yok.
- **Denetçi puanları (2. tur):**

  | Ölçüt | Puan |
  |---|---|
  | Doğruluk | 9 |
  | Fayda ve özgünlük | 8 |
  | EEAT ve marka | 9 |
  | Spam riski yokluğu | 9 |
  | Türkçe | 9 |
  | SEO | 8 |
  | Okunabilirlik | 8 |

  Kritik sorun yok.
- **Doğrulanan iddialar:** 15 iddia grubunun hepsi doğru. 14'ü resmi Google sayfalarından, ajansla ilgili olan repodan doğrulandı.
- **Revizyon:** 1 tur. 1. turda doğruluk 5 aldı; Akıllı kampanyada arama terimleri raporunun olmadığı iddiası yanlıştı. Bu tur düzeltildi.
- **Kontroller:**
  - `ajan-kontrol.mjs`: "1838 kelime, kontroller temiz"
  - `npm run build`: başarılı
  - `benzerlik.py`: TEMİZ, en yüksek değer 0.003
- **Yayını engellemeyen not:** SSS 4'ün cevabı 82 kelime; rehber 40-80 kelime istiyor.
- **Ek düzeltme (site sahibinin isteğiyle, 2026-12-11):** content/ajan/sakarya-sosyal-medya-ajansiyla-calismak.json kapanışındaki eski telefon 0531 633 95 96, doğru numara 0501 614 54 54 ile değiştirildi (lib/cms-defaults.ts ve lib/contact.ts'teki numara). Yalnızca bu numara değişti; slug ve diğer metin aynı. ajan-kontrol.mjs: "1983 kelime, kontroller temiz".
