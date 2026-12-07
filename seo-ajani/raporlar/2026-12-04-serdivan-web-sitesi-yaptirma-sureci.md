KARAR: YAYINLA
BASLIK: Sakarya'da Web Sitesi Yaptırma: Gerekli mi, Süreç Nasıl İşler, Sizden Ne İstenir?

- **İş türü:** Yeni blog yazısı (yerel) — `content/ajan/serdivan-web-sitesi-yaptirma-sureci.json`, kategori Web Tasarım, ilgili hizmet serdivan-web-tasarim.
- **Hedef kelime:** sakarya web sitesi yaptırma
- **Açı:** Küçük işletme sahibinin gözünden: önce "site gerçekten gerekli mi, İşletme Profili ve Instagram yeter mi?" (sektöre göre kısa kararlar), sonra süreç hafta hafta ve her aşamada işletme sahibinden ne istendiği, süreci uzatan beş neden, yayından sonraki ilk 30 gün listesi. Rakam ve fiyat yok; örnek takvim hizmet sayfasındaki aralıklarla (tek sayfa genellikle 2-3 hafta, kurumsal site çoğunlukla 4-8 hafta) uyumlu ve "örnek" diye sunuluyor.
- **Neden seçildi:** Kelime havuzunda bu kelime için kardeş aday serdivan; plusdijital Search Console'da ~11,1. sırada. Önceki planın "kardeş sitelere bir sonraki yerel aday: web tasarım" notuyla uyumlu.
- **Kardeş sitelerin durumu:** plusdijital'in web sitesi seçimi/brief/teslim kontrolü yazısı ve fiyat yazıları tekrar edilmedi (sahiplik tek cümle). Kardeş site atfı yok.
- **Rakip özeti:** Ana kelimede ve Serdivan varyantında sonuçlar neredeyse tamamen armut.com ilçe listeleri; "süreç" ve "gerekli mi" aramalarında platform/kendin-yap rehberleri. Hiçbiri "site gerekli mi" sorusunu dürüst tartışmıyor ya da işletme sahibinin iş yükünü anlatmıyor. Şüpheli içerik görülmedi.
- **Denetçi puanları (tur 2):** doğruluk 9, fayda ve özgünlük 9, EEAT ve marka 9, spam riski yokluğu 9, Türkçe 8, SEO 8, okunabilirlik 9. Kritik sorun yok.
  - Tur 1 REVIZE (Türkçe 7): girişte çekimsiz anahtar kelime (doldurma izi), "dört nokta / beş madde" tutarsızlığı, ajans deneyimi gibi okunan ifade, kaynaksız "haftalar" süresi, "ilke olarak uyguluyoruz" → "öneriyoruz", 6563 md. 6 cümlesinin "bireysel müşterilere" daraltılması.
- **Doğrulanan iddialar:** 14 iddianın 14'ü doğrulandı (Google Search Central başlangıç rehberi ve mobil öncelikli dizine ekleme, Search Console Yardım 34592, İşletme Profili Yardım 3039617, KVKK md. 10, 6563 sayılı Kanun md. 6, 12.11.2025 tarihli sağlık tanıtım yönetmeliği; ajans cümleleri services-b.ts ve marka rehberiyle uyumlu).
- **Revizyon sayısı:** 1
- **Kontrol:** `node scripts/ajan-kontrol.mjs` → "✅ 1912 kelime, kontroller temiz" (tek UYARI: "ana anahtar kelime metinde hiç geçmiyor" — betik ifadeyi yalnızca çekimsiz arıyor; title/metaTitle/H1'de "Sakarya'da Web Sitesi Yaptırma", girişte ve açıklamada çekimli hâli var; denetçi doldurma izi olmaması için böyle kalmasını önerdi). `npm run build` hatasız.
- **Benzerlik:** `benzerlik.py` → TEMİZ (en yüksek 0,005; eşik 0,20). Betik content/ajan/*.json dosyalarını taramadığı için denetçi elle ölçtü: en yüksek 0,003.
- **İsteğe bağlı notlar:** SSS'deki "dört şey" listesi noktalı virgülle ayrılabilir; "hale" → "hâle"; "İlk görüşme" maddesi daha akıcı yazılabilir.
- **İnsan gerekli:** `scripts/benzerlik.py` desen listesine `content/ajan/*.json` eklenmeli (şu an ajan yazıları birbirine karşı ölçülmüyor).
