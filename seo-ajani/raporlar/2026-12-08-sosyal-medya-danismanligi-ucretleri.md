KARAR: YAYINLA
BASLIK: Sosyal Medya Danışmanlığı Ücretleri: Danışmanlık mı, Tam Yönetim mi?

- **İş türü:** Yeni blog yazısı (`content/ajan/sosyal-medya-danismanligi-ucretleri.json`)
- **Hedef kelime:** sosyal medya danışmanlığı fiyatları
- **Açı:** "Danışmanlık mı, tam yönetim mi?" sorusu, içeriğini kendi üreten Serdivan/Sakarya işletmesi gözüyle. Ücreti oluşturan kalemler, danışmanlığın satış biçimleri, yettiği ve yetmediği durumlar, işletme türüne göre örnekler, danışmanlık sonunda elde kalması gerekenler. TL fiyat yok.

## Neden seçildi
Sosyal medya fiyat kümesi bu site için en uygun aday. Yönetim fiyatları konusunda sitenin elle yazılmış yazısı ve plusdijital'in yazısı zaten var; danışmanlık ücreti alt kümesinde üç sitede de sayfa yok (plusdijital yalnızca ~51. sırada).

## Kardeş sitelerin durumu
- plusdijital.com: `sosyal-medya-yonetimi-fiyatlari` yazısı var (benzerlik 0,000); danışmanlık sayfası yok.
- sakaryaseoajansi.com: bu kelimede gösterim yok.
- Kardeş link verilmedi (marka rehberi metin içi link kullanmıyor).

## Rakip özeti
İlk sayfayı büyük ölçüde pazar yeri fiyat sayfaları dolduruyor ve danışmanlıkla yönetimi aynı kategoride topluyor. Rakiplerde danışmanlığın biçimlerini ayıran, karar aracı ya da çıktı tanımı veren bir yazı yok.

## Denetçi puanları
doğruluk 9 · fayda ve özgünlük 8 · E-E-A-T ve marka 9 · spam riski yokluğu 8 · Türkçe 8 · SEO 8 · okunabilirlik 9. Kritik sorun: 0.
İsteğe bağlı öneriler: "genellikle dört biçimde satılır" genellemesini yumuşatmak, üniversite çevresi kafe örneğindeki "yaz sezonu" ifadesi, iki doğal olmayan ifade, "öneriler unutulur" tekrarı.

## Doğrulama
- Doğrulanan iddia sayısı: 10 (Meta İşletme ve Instagram Yardım Merkezi Türkçe sayfaları; ajans iddiaları `content/services-a.ts` ve marka rehberiyle uyumlu).
- Revizyon sayısı: 0

## İnsan gerekli
`content/ajan/sakarya-sosyal-medya-ajansiyla-calismak.json` yazısında telefon 0531 633 95 96 yazıyor (rehber ve `lib/cms-defaults.ts`: 0501 614 54 54); ayrıca rehberde dayanağı olmayan "ücretsiz ilk görüşme" ifadesi var.
`scripts/benzerlik.py` `content/ajan/*.json` dosyalarını taramıyor; denetçi bu karşılaştırmayı elle yaptı (en yüksek 0,015).

## Kontrol ve benzerlik
- `node scripts/ajan-kontrol.mjs content/ajan/sosyal-medya-danismanligi-ucretleri.json` → ✅ 1628 kelime, kontroller temiz
- `npm run build` → hatasız
- `python3 scripts/benzerlik.py` → TEMİZ (en yüksek 0,013); kardeş ajan JSON yazılarıyla elle ölçüm en yüksek 0,015
