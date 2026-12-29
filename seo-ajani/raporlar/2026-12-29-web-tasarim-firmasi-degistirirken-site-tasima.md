KARAR: YAYINLA
BASLIK: Web Tasarım Firmanızı Değiştirirken Sitenizi, Alan Adınızı ve E-postanızı Nasıl Kaybetmezsiniz?

- **İş türü:** Yeni blog yazısı (`content/ajan/web-tasarim-firmasi-degistirirken-site-tasima.json`)
- **Hedef kelime:** sakarya web tasarım firmaları (yerel, ticari; öncelik 93)
- **Açı:** Sitesi olan Serdivan/Sakarya işletmesi web tasarım firmasını değiştirirken alan adı, hosting, e-posta ve erişimleri nasıl kaybetmez. Firma seçimi değil, geçişin kendisi.
- **Neden seçildi:** Web tasarım kümesi bu turun en yüksek öncelikli yerel kümesi ve gösterimleri artıyor (plusdijital bu kelimede 62→132 gösterim, 12,2. sıra); serdivan bu kelimelerde hiç yok. Serdivan'ın son üç işi reklam kümesindeydi.
- **Kardeş sitelerin durumu:** plusdijital'in "anahtarlar sizde mi" bölümü (Search Console rolleri, KVKK) ve sakaryaseo'nun teknik SEO teslim kontrolü tekrar edilmedi. 301'in teknik kurulumu yazılmadı.
- **Rakip özeti:** İlk sonuçlar ağırlıkla dizin/pazar yeri (armut, firmasec). Rehber türü rakipler (Hostinger, ikas, Ticimax, wpbeginner, NameSilo) genel hosting taşımasını anlatıyor; .tr/TRABİS ayrımı, MX/e-posta riski, hazır platformda taşınamama, eski firmaya talep şablonu ve "firma cevap vermiyor" akışı rakiplerde yok.
- **Denetçi puanları (tur 2):** doğruluk 9, fayda ve özgünlük 9, E-E-A-T ve marka 9, spam riski yokluğu 9, Türkçe 9, SEO 8, okunabilirlik 9. Kritik sorun yok.
- **Doğrulanan iddia:** 24/24 (TRABİS SSS, İnternet Alan Adları Tebliği, ICANN, Wix, Google Search Central, Google Workspace, İşletme Profili yardım).
- **Revizyon sayısı:** 1 (tur 1 REVIZE: alan adı sorgusunun hak sahibini değil kayıt kuruluşunu gösterdiği düzeltildi; tekrar eden örnek kişi değiştirildi; ajans cümlesi teklif diline çevrildi).
- **Kontrol çıktısı:** `node scripts/ajan-kontrol.mjs` → "✅ 2087 kelime, kontroller temiz". `npm run build` başarılı.
- **Benzerlik çıktısı:** `scripts/benzerlik.py` → TEMİZ (en yüksek 0,003). Denetçinin ek ölçümünde serdivan `content/ajan/*.json` yazılarıyla en yüksek 0,009 (eşik 0,20).
- **İsteğe bağlı (sonraki güncelleme):** metaTitle'a "Sakarya" eklenebilir; girişteki "kayıpların çoğu erişimle ilgilidir" genellemesi yumuşatılabilir.
- **İnsan gerekli:** `seo-geo-ajani/scripts/benzerlik.py` serdivan'ın `content/ajan/*.json` yazılarını taramıyor.
