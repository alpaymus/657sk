# 657 Sayılı Devlet Memurları Kanunu — Gereksinim İzlenebilirlik Matrisi (RTM)

**Belge Kodu:** RTM-657-MASTER | **Standart:** BABOK Requirements Traceability Matrix

| Kanun Maddesi | Konu | İş Kuralı ID | SQL Tablosu | JSON Anahtarı | Kullanıcı Hikayesi | SOP / Algoritma |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Md. 14 | Mal Bildirimi (`0` ve `5` Yıllar) | `BR-657-014` | `mal_bildirimi` | `mal_bildirimi_yillar` | `US-014` | SRS-FR01 |
| Md. 36 | Öğrenim Giriş & Lisansüstü İntibak | `BR-657-036` | `personel` | `ogrenim_giris_derece` | `US-036` | `SOP-09` / Python İntibak |
| Md. 54–58 | Adaylık Süreci & 3 Yıl Yasak | `BR-657-054` | `adaylik_egitim` | `adaylik_min_max_gun` | `US-054` | `SOP-05` |
| Md. 62–63 | Mehil Müddeti (`1g` / `15g`) | `BR-657-062` | `atama_hareket` | `mehil_suresi_gun` | `US-062` | `SOP-04` |
| Md. 64 | Otomatik Kademe & 8 Yıl Ödülü | `BR-657-064` | `terfi_intibak` | `sekiz_yil_odul_kademe` | `US-064` | `SOP-09` / Python Terfi |
| Md. 68/B | Torba Kadro Atama (`12/10/8y`) | `BR-657-068B` | `atama_hareket` | `torba_kadro_yil_sarti` | `US-068B` | `SOP-02` |
| Md. 92–97 | İstifa & Müstafi (`6a/1y/3y`) | `BR-657-097` | `personel` | `istifa_bekleme_gun` | `US-097` | `SOP-07` |
| Md. 102–108 | Yıllık, Mazeret, Refakat & Aylıksız İzin | `BR-657-102` | `izin_bakiye`, `izin_talep` | `yillik_izin_gunleri` | `US-102` | `SOP-03` |
| Md. 124–136 | Disiplin Cezaları & Zamanaşımı | `BR-657-127` | `disiplin_kayit` | `disiplin_za_gun` | `US-127` | `SOP-01` |
| Md. 137–145 | Görevden Uzaklaştırma (`2/3` Maaş) | `BR-657-141` | `gorevden_uzaklastirma` | `acikta_maas_orani` | `US-141` | `SOP-06` |
| Md. 146–186 | Maaş Tahakkuku & Kıst Aylık İadesi | `BR-657-164` | `bordro_tahakkuk` | `maas_odeme_gunu` | `US-164` | Python Bordro Motoru |
| Md. 202–206 | Aile ve Çocuk Yardımı Ödeneği | `BR-657-202` | `aile_yardimi_beyan` | `aile_yardim_gosterge` | `US-202` | Python Aile Yardımı |
