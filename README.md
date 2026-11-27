# Mantıklı mı?

**Alayım mı, yapayım mı? Önce hesapla.**
Günlük kararları güncel resmî rakamlarla hesaplayan ücretsiz bir site: **[mantiklimi.com.tr](https://mantiklimi.com.tr)**

Berk Ataş'ın bağımsız, bireysel projesidir. Tasarımı, hesap modelleri, içerikleri ve kodu tarafımdan geliştirildi.

![Ana sayfa](gorseller/ana-sayfa.jpg)

## Ne yapıyor?

Her araç tek bir "mantıklı mı?" sorusuna rakamla cevap verir: iki seçenek arasında karar, bilinmeyen bir kural ya da harç ve akılda yapılamayacak bir hesap. Sayfa açılınca doğrudan hesaplayıcı gelir; her sonucun altında kaynağı, son kontrol tarihi ve formülü yazar.

| Kategori | Araçlar |
|---|---|
| Para ve alışveriş | Yurt dışından telefon (IMEI harcı dahil), KYK kredisi, Work and Travel, kart borcunu asgariyle ödemek, bedelli askerlik, askerlik borçlanması |
| Ev ve enerji | Ev arkadaşıyla eve çıkmak, klima mı doğalgaz mı, elektrikli cihaz tüketimi |
| Okul ve sınav | Erasmus hibesi, dersi finale bırakmak (harf notu), YKS puanı, KPSS puanı |
| İş ve kariyer | Memur maaşı, yüksek lisansın maaşa etkisi, bölüm istihdam ve kazanç (TÜİK), mezun GSS primi |

![Araç sayfası](gorseller/arac-sayfasi.jpg)

## Öne çıkan özellikler

- **Güncel ve kaynaklı rakamlar:** harç, tarife, katsayı ve oranlar tek bir merkezi tablodan gelir; her rakamın kaynağı ve kontrol tarihi tutulur, aylık kontrol edilir.
- **Kendi site üreticisi:** sayfalar, menü, site haritası, yapılandırılmış veri (JSON-LD) ve `llms.txt` tek bir Python üreticisiyle oluşturulur; çerçeve (framework) kullanılmaz.
- **Testli hesaplar:** her hesaplayıcı için yazılmış 2.400'ü aşkın otomatik kontrol, siteyi her üretimde doğrular.
- **Gizlilik önce:** hesaplar tamamen tarayıcıda yapılır, girilen rakamlar sunucuya gitmez; üyelik ve form yok. KVKK aydınlatma metni ve çerez onayı (Avrupa'da Google'ın onaylı penceresi) var.
- **Erişilebilir ve hızlı:** WCAG 2.1 AA hedefli kontrast ve klavye kullanımı, içerik güvenlik politikası (CSP), yerel yazı tipi, sayfa başına ~66 KB.
- **Açık ve koyu tema**, telefona özel sade düzen, paylaşım görseli ve bağlantısı.

<p>
  <img src="gorseller/koyu-tema.jpg" alt="Koyu tema" width="64%">
  <img src="gorseller/telefon.jpg" alt="Telefonda ana sayfa" width="30%">
</p>

## Teknik

Python (site üreticisi, veri işleme) · HTML, CSS, saf JavaScript · Node.js (test altyapısı) · Cloudflare (barındırma, güvenlik başlıkları)

## Kaynak kod

Bu depo yalnız tanıtım içindir. Sitenin kaynak kodu **kapalıdır** ve gizli bir depoda tutulur.

© 2026 Berk Ataş. Tüm hakları saklıdır. Sitenin içeriği, tasarımı ve kodu izin alınmadan kopyalanamaz, çoğaltılamaz ve dağıtılamaz.
