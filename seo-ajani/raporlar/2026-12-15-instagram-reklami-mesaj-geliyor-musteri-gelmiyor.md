KARAR: YAYINLA
BASLIK: Instagram Reklamı Mesaj Getiriyor Ama Müşteri Gelmiyor mu? (Sakarya)

- **İş türü:** Yeni ajan yazısı (`content/ajan/instagram-reklami-mesaj-geliyor-musteri-gelmiyor.json`), kategori Sosyal Medya Reklamları, ilgili hizmet `serdivan-instagram-reklam-yonetimi`.
- **Hedef kelime ve açı:** "sakarya sosyal medya reklam ajansı" (yerel). Serdivan/Sakarya küçük işletmesi gözüyle teşhis: Instagram reklamı beğeni ya da mesaj getiriyor ama müşteri gelmiyor. Dört kopma noktası (seçilen hedef, konum ayarı, mesaja ilk cevap, sayım/takip), 8 maddelik kontrol listesi. Fiyat yok.
- **Neden seçildi:** Son 30 günde sitede Meta/Instagram reklamı yazısı yoktu; kelime yerel ve ticari niyetli. Haftanın yerel işi.
- **Kardeş siteler:** plusdijital'in Meta reklam kurulum rehberiyle örtüşen kurulum, Pixel/CAPI ve WhatsApp reklamı konuları dışarıda bırakıldı. Bu turda aynı kelimeye başka sitemiz yazmadı. Kardeş site linki yok.
- **Rakip özeti:** İlk sonuçlar CRM blogları, altyapı blogları ve forumlar; "mesaj var, müşteri yok" durumunu adım adım teşhis eden Türkçe sayfa yok. Konum ayarındaki varsayılan işaretli genişletme kutusunu işleyen rakip yok.
- **Denetçi puanları (tur 2):**

  | Ölçüt | Puan |
  |---|---|
  | Doğruluk | 8 |
  | Fayda ve özgünlük | 9 |
  | E-E-A-T ve marka | 8 |
  | Spam riski yokluğu | 9 |
  | Türkçe | 8 |
  | SEO | 8 |
  | Okunabilirlik | 9 |

- **Doğrulanan iddia:** Meta Şeffaflık Merkezi'ndeki 3 iddia birincil kaynakta, konum ayarı iddiaları Meta metnini alıntılayan ikincil kaynakta doğrulandı. Altı reklam amacı, Öne Çıkar farkı ve "Yalnızca şu anki şehir" etiketi denetçi tarafından "doğrulanamadı" (Meta yardım sayfaları JS ile yüklendiği için okunamadı); brief aynı gün okumuştu.
- **Revizyon sayısı:** 1 tam tur (tur 1 REVIZE: bölüm 6 mantık hatası, başlık/gövde tutarlılığı, dil bilgisi, "hâle", deneyim genellemeleri yumuşatıldı, 1773→1715 kelime) + denetçinin tur 2'de önerdiği tek dil düzeltmesi ("mesajlara kimse bakmıyorsa").
- **Kontroller:**
  - `node scripts/ajan-kontrol.mjs`: 1715 kelime, kontroller temiz
  - `npm run build`: hatasız
  - `benzerlik.py`: TEMİZ (en yüksek 0.004); content/ajan yazılarıyla elle 5-gram karşılaştırması en yüksek %1,8
- **İnsan gerekli:** `content/blog-c.ts` içindeki `serdivan-kafe-restoran-instagram-reklami` yazısı (satır ~120, 178, 210 ve SSS) konum ayarını Meta'nın eski seçenekleriyle anlatıyor ve bu yeni yazıyla çelişiyor; ajan bu dosyaya dokunamaz, elle güncellenmeli.
