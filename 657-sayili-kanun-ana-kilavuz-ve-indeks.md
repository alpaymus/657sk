# 657 Sayılı Devlet Memurları Kanunu — Ana Kılavuz ve Bütünleşik İndeks

**Belge Kodu:** IDX-657-MASTER | **Kapsam:** Kısım I–IX (Madde 1–239), Ek Madde 1–44, Geçici Maddeler ve I–IV Sayılı Cetveller

## 1. Üretilen Doküman Envanteri Özeti
* **01-kurumsal-pdf-ve-sunum:** Bütünleşik Master Kitap, Kurumsal Ana Kılavuz, Eğitim & Sınav Kitabı, 9 SOP PDF'i, Denetim Formları PDF'i, RTM PDF'i, RBAC/API PDF'i, Teslimat Raporu PDF'i, Yönetici Sunumu (PPTX).
* **02-is-analizi-ve-srs:** Ana Kılavuz, BABOK Metodoloji Rehberi, SRS Master, Sözlük, İş Kuralları Kataloğu, Karar Tabloları, İstisna Senaryoları, İzlenebilirlik Matrisi (RTM), Teslimat Raporu.
* **03-operasyon-sop-ve-denetim:** 6 Bölümlü Nihai SOP (SOP-01—09), Tek Tip SOP, Standart SOP, Görsel BPMN Haritaları, Zorunlu Belgeler, İstisna & Denetim Kontrolleri, Form Şablonları.
* **04-yazilim-mimarisi-ve-kod:** Birleşik Teknik Mimari, Veritabanı Şeması (ERD/SQL), JSON Kural Seti, Bordro & Terfi Algoritmaları, REST API Spesifikasyonu, RBAC Matrisi, User Stories & Gherkin AC.
* **05-zihin-haritasi-ve-egitim:** %100 Madde Bazlı Zihin Haritası, Detaylı Alt Zihin Haritaları, 8 Örnek Vaka & 60 Soruluk Soru Bankası.

## 2. Kanun Yapısı ve Sistem Modülleri Hızlı İndeksi
| Kısım | Madde Aralığı | Başlık | Yazılım Modülü |
| :--- | :--- | :--- | :--- |
| Kısım I | Md. 1–31 | Genel Hükümler, Ödevler, Haklar ve Yasaklar | Çekirdek Özlük, Mal Bildirimi (`0` ve `5` yıllar) |
| Kısım II | Md. 32–45 | Sınıflandırma (12 Hizmet Sınıfı, Derece/Kademe, Ek Gösterge) | Kadro Yönetimi & İntibak Motoru |
| Kısım III | Md. 46–57 | Devlet Memurluğuna Alınma (`%3` Engelli Kotası, 1–2 Yıl Adaylık) | İşe Alım & Adaylık Takip Modülü |
| Kısım IV | Md. 58–145 | Atama, Terfi, 68/B, Nakil, İstifa, İzinler, Disiplin ve Açığa Alma | Kariyer, İzin, Disiplin & Açığa Alma Modülleri |
| Kısım V | Md. 146–186 | Mali Hükümler (Ayın 15'i Peşin Maaş, Kıst İade, Vekalet, Ek Ders) | Bordro & Tahakkuk Motoru (KBS Entegre) |
| Kısım VI | Md. 187–213 | Sosyal Haklar ve Yardımlar (Aile/Çocuk, Doğum, Ölüm/Cenaze) | Sosyal Yardım & MERNİS Doğrulama Modülü |
| Kısım VII–IX | Md. 214–239 | Yetiştirilme (Yurt Dışı Mecburi Hizmet 2 Katı), Çeşitli & Son Hükümler | Eğitim & Yükümlülük Takip Modülü |
| Ekler | Ek Md. 1–44 | Geçici Görev (Ek Md. 8), Nöbet (Ek Md. 33), Yarım Zamanlı Çalışma (Ek Md. 43) | Ek İşlem & Kural Motoru Parametreleri |

## 3. Kritik Sayısal Eşikler ve Sabit Parametreler
* **Engelli Personel Kotası (Md. 53):** `%3`
* **Mal Bildirimi Yenileme (Md. 14):** Sonu `0` ve `5` ile biten yılların Şubat ayı sonuna kadar
* **Adaylık Süresi (Md. 54):** En az `1 yıl`, en çok `2 yıl` (Başarısızlıkta `3 yıl` memuriyet yasağı)
* **Mehil Müddeti (Md. 62):** Aynı yer `1 iş günü`, başka yer `15 gün` (Mazeretsiz aşımında `1 yıl` yasak)
* **8 Yıl Cezasızlık Ödülü (Md. 64/4):** Kesintisiz `8 yıl` disiplin cezası almayana `+1 kademe`
* **68/B Torba Kadro Şartları:** 1. Derece (`12y` Lisans / `14y` Önlisans), 2. Derece (`10y`/`12y`), 3–4. Derece (`8y`/`10y`) — EÖHS ve SHS hariç
* **İstifa Dönüş Yasakları (Md. 97):** Usulüne uygun `6 ay`, usulsüz/müstafi (`10 gün` devamsızlık) `1 yıl`, devir-teslimsiz `3 yıl`, OHAL/afette izinsiz ayrılma `ömür boyu yasak` (Max `2 defa` dönüş)
* **Yıllık İzin (Md. 102):** 1–10 yıl hizmet `20 gün`, 10+ yıl hizmet `30 gün` (+4 güne kadar yol izni; sadece 1 önceki yıl devreder)
* **Disiplin Zamanaşımı ve Savunma (Md. 127, 130):** Soruşturmaya başlama `1 ay` (İhraçta `6 ay`), mutlak ceza zamanaşımı `2 yıl`, yazılı savunma en az `7 gün`, itiraz `7 gün`, özlükten silinme `5 yıl` (Uyarma/Kınama) / `10 yıl` (Kesme/Kademe)
* **Görevden Uzaklaştırma (Md. 141–145):** `2/3` maaş, `10 iş günü` içinde soruşturma başlangıcı, disiplinde max `3 ay`, cezada `2 ayda bir` inceleme, aklanmada `1/3` iade
