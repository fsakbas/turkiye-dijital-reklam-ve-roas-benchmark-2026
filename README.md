# Türkiye Google Ads TBM Endeksi — açık veri (2026.12)

Türkiye'de Google Ads arama reklamlarında sektörlere göre tıklama başı maliyet (TBM). Her ay güncellenir; güncel ve ayrıntılı sürüm: **https://212medya.com.tr/google-ads-tbm-endeksi/**

Yayıncı: [212 Medya](https://212medya.com.tr) (Resmî Google Partner) · Lisans: CC BY 4.0 · Güncelleme: 2026-12-14

> Bu depo Aralık 2026'da yeniden oluşturuldu. Önceki sürümdeki sektör ROAS/CPL değerleri, kalite puanı katsayıları ve CAPI etkisi gibi kaynağı gösterilemeyen tahminler kaldırıldı; tüm rakamlar aşağıdaki yöntemle ölçülen verilerdir.

## Dosyalar

- `tr-dijital-reklam-tbm-roas-2026.json` — 20 sektör, her sektörde 8 kelimelik sepet, yönetilen hesap toplamı, yöntem
- `tr-dijital-reklam-tbm-roas-2026.csv` — sektör özeti
- `Turkiye-Dijital-Reklam-Google-Ads-Meta-SEO-Rehberi-2026.pdf` — endeks sayfasının PDF'i
- `Turkiye-Dijital-Reklam-ROAS-Analizi-2026.ipynb` — CSV'yi okuyan örnek defter

## Sektörlere göre TBM (TL, KDV hariç)

| Sektör | Ortalama TBM | Medyan TBM | Sayfa üstü teklif | Aylık aranma | Yıllık aranma değişimi |
|---|---|---|---|---|---|
| Eğitim ve Kurslar | 344,32 | 84,4 | 49,06 – 488,46 | 65.660 | +18,6% |
| Dijital Pazarlama Hizmetleri | 256,75 | 327,84 | 72,13 – 952,25 | 46.380 | -19% |
| Nakliyat ve Lojistik | 218,64 | 175,15 | 61,44 – 262,62 | 167.920 | +4% |
| B2B Yazılım ve SaaS | 156,81 | 268,36 | 27,8 – 218,45 | 87.330 | -20,1% |
| Temizlik ve Ev Hizmetleri | 104,61 | 106,91 | 30,63 – 118,9 | 268.500 | +2,3% |
| Estetik, Saç Ekimi ve Medikal Güzellik | 83,85 | 77,62 | 18,63 – 104,65 | 143.600 | -10,7% |
| İSG (OSGB) ve Belgelendirme | 70 | 85,35 | 19,07 – 83,57 | 35.680 | -19,8% |
| Oto Servis ve Bakım | 68,22 | 36,76 | 30,56 – 129,43 | 116.480 | +11,5% |
| Psikolog ve Diyetisyen | 66,24 | 66,79 | 19,31 – 78,59 | 124.900 | -12,6% |
| Sigorta ve Finans | 61,12 | 74,81 | 19,41 – 57,31 | 646.100 | -25,3% |
| Diş Klinikleri | 43,33 | 41,66 | 15,76 – 90,43 | 177.800 | +0,6% |
| Yangın ve Güvenlik Ekipmanları | 39,4 | 50,47 | 10,03 – 80,25 | 87.800 | -21,4% |
| Düğün ve Organizasyon | 28,25 | 27,88 | 9,76 – 44,65 | 114.800 | -10% |
| Turizm ve Konaklama | 24,37 | 21,51 | 8,39 – 28,93 | 809.200 | +1% |
| Spor Salonu ve Pilates | 22,95 | 23,11 | 13,08 – 57,45 | 440.800 | +5,3% |
| Kuaför ve Güzellik Salonları | 21,92 | 24,2 | 11,06 – 47,13 | 436.600 | +6,5% |
| Veteriner ve Evcil Hayvan | 19,2 | 22,88 | 7,46 – 26,9 | 523.700 | -0,1% |
| İnşaat, Tadilat ve İç Mimarlık | 18,19 | 43,98 | 4,8 – 26,26 | 208.480 | -21,9% |
| E-ticaret ve Perakende | 12,91 | 10,11 | 3,72 – 14,74 | 339.200 | -12,2% |
| Emlak ve Konut Projeleri | 6,94 | 13,3 | 1,47 – 11,17 | 180.390 | -14,4% |

## Yönettiğimiz hesaplarda gerçekleşen

2026-09-15 – 2026-12-13: 12 hesap, 18.075 tıklama. Ortalama TBM 26,82 TL, hesap medyanı 21,56 TL, medyan tıklama oranı %6,32, medyan dönüşüm oranı %2,82.

## Yöntem

- Google Ads Keyword Planner generateKeywordHistoricalMetrics — Türkiye (2792), Türkçe (1037), Google Arama
- Her sektör için sabit 8 ticari niyetli kelime; sepet her ay aynı kalır.
- Ortalama TBM: Google'ın bildirdiği ortalama TBM, aylık aranma hacmiyle ağırlıklı.
- Medyan TBM: Sepetteki kelimelerin TBM medyanı.
- Yıllık değişim: Son 12 ay toplam aranma / önceki 12 ay (2024-12 – 2026-11).
- Avukatlık: Türkiye'de avukat reklamı yasak, Keyword Planner veri vermiyor.

## Atıf

`212 Medya, Türkiye Google Ads TBM Endeksi 2026.12, https://212medya.com.tr/google-ads-tbm-endeksi/`
