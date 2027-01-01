KARAR: TASLAK
BASLIK: Emlak Ofisi İçin Dijital Pazarlama: Serdivan'da Portal Dışında Kendi Kanallarınızı Kurmak

**Taslak nedeni:** İki revizyon turundan sonra bağımsız denetçi (3. denetim) hâlâ REVIZE verdi. Kalan tek kritik sorun: "Yasal kurallar" bölümünün 1. paragrafının son cümlesi ("... 12. maddeye 2023 ve 2025'te internet ilanlarına dair yeni fıkralar eklendi"). 2023 değişikliği yeni fıkra eklemedi, mevcut 12/2'yi genişletti; yeni fıkra (12/3) yalnızca 2025'te eklendi. Denetçinin önerisi: bu cümleyi tamamen çıkarmak (2023 ve 2025 değişiklikleri iki paragraf aşağıda tarihleriyle zaten doğru anlatılıyor). Cümle çıkarılırsa denetçiye göre yazı yayına hazır.

- **İş türü:** yeni yazı (content/ajan/serdivan-emlak-ofisi-dijital-pazarlama.json)
- **Hedef kelime:** emlak dijital pazarlama (ikincil: emlak sektöründe dijital pazarlama, emlak ofisi reklamı, emlakçı instagram reklamı, emlak google reklamı, serdivan emlak ofisi)
- **Açı:** Serdivan/Sakarya'daki küçük emlak ofisinin gözünden; ilan portalları ile ofisin kendi kanalları (İşletme Profili, WhatsApp, Instagram, reklam) arasında iş bölümü, internet ilanı kuralları (Taşınmaz Ticareti Hakkında Yönetmelik), Meta ve Google konut reklamı kısıtlarının hangi bölgelerde geçtiği, SAÜ Esentepe Kampüsü nedeniyle dönemsel kiralık talebi, "bu hafta 5 iş".
- **Neden seçildi:** Serdivan'da son 30 günde web, sosyal medya fiyatı, Google Ads, Meta, rapor ve TikTok kümeleri yazıldı; sektörel küme boştu, emlak marka rehberindeki hedef sektörlerden biri. Hacim düşük (toplam ~5 gösterim); amaç kümeyi çeşitlendirmek.
- **Kardeş siteler:** plusdijital /emlak-sektorunde-dijital-pazarlama/ (kelimede 43,5. sıra; genel strateji listesi açısı, tekrar edilmedi). sakaryaseo'da emlak yazısı yok.
- **Rakip özeti:** İlk sonuçlar yabancı içerik çevirisi, araç tanıtımı, dizin ve akademik metin. Türkiye'deki küçük emlak ofisine dönük, yasal çerçeveyi ve platform kısıtlarının bölgesini anlatan rehber yok.
- **Denetçi puanları (3. denetim):** doğruluk 7, fayda/özgünlük 9, EEAT/marka 9, spam riski yokluğu 9, Türkçe 9, SEO 8, okunabilirlik 8.
- **Doğrulanan iddialar:** 2. denetimde 22 iddiadan 20'si doğrulandı; 3. denetimde Resmî Gazete 2018/2020/2023/2025 metinleri, Meta, Google, İşletme Profili ve SAÜ kaynakları doğrulandı; tek sorun yukarıdaki cümle.
- **Revizyon sayısı:** 2 (her turda denetçi önerisiyle tarih cümlesi düzeltildi; 1. ve 2. turun önerdiği ifadeler de kısmen hatalı çıktı).
- **Kontrol:** `node scripts/ajan-kontrol.mjs` → 2117 kelime, kontroller temiz. `npm run build` → başarılı (1. revizyon sonrası).
- **Benzerlik:** `benzerlik.py` → TEMİZ (en yüksek 0.002). Denetçinin JSON metnini çıkararak yaptığı ayrı ölçüm: en yüksek 0.015 (instagram-reklami-mesaj-geliyor-musteri-gelmiyor.json).
- **İnsan gerekli:** seo-geo-ajani `scripts/benzerlik.py` `content/**/*.json` dosyalarını taramıyor ve hedef JSON'u çözmeden okuyor; serdivan ajan yazıları birbiriyle karşılaştırılmıyor.
