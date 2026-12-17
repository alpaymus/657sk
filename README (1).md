# 657 Sayılı Devlet Memurları Kanunu — Dijital Dönüşüm, İş Analizi ve Teknik Mimari Arşivi

[![Lisans: MIT](https://img.shields.io/badge/Lisans-MIT-blue.svg)](LICENSE)
[![Mevzuat: 657 Sayılı Kanun](https://img.shields.io/badge/Mevzuat-657%20Sayılı%20DMK-0f172a.svg)](https://www.mevzuat.gov.tr)
[![Standart: BABOK & BPMN 2.0](https://img.shields.io/badge/Standart-BABOK%20%7C%20BPMN%202.0-2563eb.svg)](#)
[![Durum: Tamamlandı](https://img.shields.io/badge/Durum-v3.1%20Tam%20Set-16a34a.svg)](#)

Bu depo; **657 sayılı Devlet Memurları Kanunu**'nun tüm kısımlarını (**Kısım I–IX**, **Madde 1–239**, **Ek Madde 1–44**, **Geçici Maddeler** ve **I–IV Sayılı Cetveller**) kurumsal insan kaynakları (İK) süreçleri, yazılım geliştirme yaşam döngüsü (SDLC) ve iç denetim standartlarına uygun olarak modelleyen kapsamlı bir açık kaynak iş analizi ve teknik mimari setidir.

---

## 🎯 Öne Çıkan Çıktılar (Ana Başvuru Kaynakları)

* **📘 Bütünleşik Master Kitap (`01-kurumsal-pdf-ve-sunum/657-sayili-kanun-butunlesik-master-kitap.pdf`):** Sözlükten iş kurallarına, karar tablolarından yazılım mimarisine ve 68 vaka/soru bankasına kadar tüm çalışmaları mantıksal sırayla tek ciltte birleştiren ana başvuru kitabı.
* **⚙️ 6 Bölümlü Nihai Standart Operasyon Prosedürleri (`03-operasyon-sop-ve-denetim/657-sayili-kanun-6-bolumlu-nihai-sop.md`):** Kurumdaki 9 temel İK sürecini (**SOP-01 — SOP-09**) tek tip 6 katmanlı mimaride (*1. Sözlük + 2. Karar Tablosu + 3. BPMN 2.0 Akışı + 4. Formüller + 5. Zorunlu Belgeler & Sistem Kayıtları + 6. İstisnalar & Sayıştay Denetim Kontrolleri*) standartlaştıran ana operasyon rehberi.
* **🧭 BABOK v3 Metodoloji ve Teknik Eşleştirme Rehberi (`02-is-analizi-ve-srs/657-sayili-kanun-babok-metodoloji-rehberi.md`):** Kanunun hangi bölümlerinde hangi BABOK v3 iş analizi tekniklerinin neden kullanıldığını açıklayan metodoloji kılavuzu.

---

## 📂 Güncel Depo Dizin Yapısı (36 Dosya)

```text
657-sayili-kanun-is-analizi/
├── README.md                                                     # Proje ana dizini ve kullanım rehberi (Bu dosya)
├── LICENSE                                                       # MIT Açık Kaynak Lisansı
│
├── 01-kurumsal-pdf-ve-sunum/                                     # Baskıya Hazır Kurumsal PDF Kitapları & Yönetici Sunumu
│   ├── 657-sayili-kanun-butunlesik-master-kitap.pdf              # Tüm çalışmaları tek ciltte birleştiren ana kitap
│   ├── 657-sayili-kanun-kurumsal-ana-kilavuz.pdf                 # Yönetici özeti ve temel karar tabloları kılavuzu
│   ├── 657-sayili-kanun-egitim-ve-basvuru-kitabi.pdf             # 8 analitik vaka çözümü + 60 soruluk sınav kitabı
│   ├── 657-sayili-kanun-standart-operasyon-prosedurleri-sop.pdf  # 9 operasyon prosedürü (SOP-01—09) baskı PDF'i
│   ├── 657-sayili-kanun-denetim-kontrol-listesi-ve-formlar.pdf   # İç denetim kontrol listesi ve 4 resmi form şablonu
│   ├── 657-sayili-kanun-izlenebilirlik-matrisi-rtm.pdf           # Yatay (Landscape) A4 uçtan uca RTM PDF'i
│   ├── 657-sayili-kanun-rbac-ve-api-mimarisi.pdf                 # RBAC yetkilendirme, KVKK ve HİTAP/KBS/MERNİS API PDF'i
│   ├── 657-sayili-kanun-nihai-proje-teslimat-raporu.pdf          # Proje kapanış ve teslimat envanteri PDF'i
│   └── 657-sayili-kanun-yonetici-ozeti-sunumu.pptx               # 8 slaytlık kurumsal yönetici özeti sunumu
│
├── 02-is-analizi-ve-srs/                                         # BABOK Uyumlu Analiz ve Gereksinim Dokümanları
│   ├── 657-sayili-kanun-ana-kilavuz-ve-indeks.md                 # Merkezi indeks ve sayısal eşik parametreleri
│   ├── 657-sayili-kanun-babok-metodoloji-rehberi.md              # BABOK v3 teknik seçimi ve kanun eşleştirme rehberi
│   ├── 657-sayili-kanun-srs-master.md                            # Sistem Gereksinim Spesifikasyonu (SRS) ana dokümanı
│   ├── 657-sayili-kanun-sozluk-ve-kavramlar.md                   # Aktörler, statüler ve özlük terimleri sözlüğü
│   ├── 657-sayili-kanun-is-kurallari-katalogu.md                 # Tüm maddeler için IF-THEN-ELSE iş kuralları (BR-657)
│   ├── 657-sayili-kanun-karar-tablolari-ve-durum-diyagramlari.md # İzin/disiplin/istifa matrisleri ve durum makineleri
│   ├── 657-sayili-kanun-istisna-ve-hata-senaryolari.md           # Mülga maddeler, sınır durumlar ve edge-case analizleri
│   ├── 657-sayili-kanun-izlenebilirlik-matrisi-rtm.md            # Madde -> Kural -> SQL -> JSON -> Test RTM matrisi
│   └── 657-sayili-kanun-nihai-proje-teslimat-raporu.md           # Proje kapanış ve kalite güvence raporu
│
├── 03-operasyon-sop-ve-denetim/                                  # 6 Bölümlü Nihai SOP Seti, BPMN & Denetim Formları
│   ├── 657-sayili-kanun-6-bolumlu-nihai-sop.md                   # [ANA DOSYA] SOP-01—09 (Sözlük+Tablo+BPMN+Formül+Belge+Denetim)
│   ├── 657-sayili-kanun-tek-tip-butunlesik-sop.md                # 4 katmanlı tek tip SOP-01—09 şablonu
│   ├── 657-sayili-kanun-standart-operasyon-prosedurleri-sop.md   # SOP-01—09 operasyon adımları ve SLA matrisleri
│   ├── 657-sayili-kanun-gorsel-surec-haritalari-bpmn.md          # SOP-01—09 tüm süreçlerin Mermaid BPMN akış diyagramları
│   ├── 657-sayili-kanun-surec-akislari-bpmn.md                   # Temel İK süreçleri BPMN 2.0 diyagramları
│   ├── 657-sayili-kanun-zorunlu-belgeler-ve-sistem-kayitlari.md  # SOP-01—09 zorunlu evraklar ve EBYS/HİTAP/KBS kayıtları
│   ├── 657-sayili-kanun-istisna-senaryolari-ve-denetim-kontrolleri.md # Sınır durumlar ve 18 maddelik Sayıştay kontrol listesi
│   └── 657-sayili-kanun-denetim-kontrol-listesi-ve-formlar.md    # 20 maddelik denetim listesi ve 4 resmi form şablonu
│
├── 04-yazilim-mimarisi-ve-kod/                                   # Veritabanı, Kural Motoru, API, RBAC & Algoritmalar
│   ├── 657-sayili-kanun-birlesik-teknik-mimari.md                # SRS, ERD/SQL, JSON, User Stories ve Algoritmalar tek dosya
│   ├── 657-sayili-kanun-veritabani-semasi-erd-sql.md             # Mermaid ERD diyagramı ve PostgreSQL/ANSI SQL DDL
│   ├── 657-sayili-kanun-json-kural-seti.md                       # Rule Engine ve mikroservisler için JSON konfigürasyonu
│   ├── 657-sayili-kanun-bordro-ve-terfi-algoritmalari.md         # Python ve SQL terfi, intibak, maaş ve kıst iade kodları
│   ├── 657-sayili-kanun-entegrasyon-ve-rest-api-spesifikasyonu.md# SGK HİTAP, KBS, MERNİS, EBYS ve ÖSYM API kontratları
│   ├── 657-sayili-kanun-yetkilendirme-matrisi-rbac.md            # 8 rol (R01-R08) CRUD+Approve, KVKK ve AES-256 kuralları
│   └── 657-sayili-kanun-user-stories-kabul-kriterleri.md         # Agile/BDD Gherkin kabul kriterleri ve test senaryoları
│
└── 05-zihin-haritasi-ve-egitim/                                  # Görsel Zihin Haritaları ve Vaka / Soru Bankası
    ├── 657-sayili-kanun-zihin-haritasi.md                        # %100 madde bazlı ana ve alt Mermaid zihin haritaları
    ├── 657-sayili-kanun-detayli-alt-zihin-haritalari.md          # Kısım IV (İzin/Disiplin) ve Kısım V (Mali) alt haritaları
    └── 657-sayili-kanun-ornek-vaka-ve-soru-cevap-seti.md         # 8 detaylı analitik vaka çözümü + 60 soruluk soru bankası
```

---

## 🧩 6 Bölümlü Nihai SOP Mimarisi (`SOP-01` — `SOP-09`)

`03-operasyon-sop-ve-denetim/657-sayili-kanun-6-bolumlu-nihai-sop.md` dosyasında yer alan **9 temel insan kaynakları operasyonu** (Disiplin, 68/B Torba Kadro, İzinler, Nakil, Adaylık, Açığa Alma, İstifa/Müstafi, Vekalet ve Terfi/8 Yıl Ödülü) aşağıdaki standart 6 katmanla modellenmiştir:

1. **Süreç Sözlüğü:** Sürece özgü aktörler, statüler ve hukuki kavramlar.
2. **Karar Tablosu:** Koşullar, yetki mercileri, oranlar ve yasal zamanlayıcılar (SLA).
3. **BPMN 2.0 Süreç Akışı:** Karar kapıları ve zaman aşımı dallanmalarını gösteren Mermaid diyagramları.
4. **Hesaplama Formülleri:** Tarih öteleme, kesinti, kıst maaş, vekalet oranı ve uygunluk algoritmaları.
5. **Zorunlu Belgeler ve Sistem Kayıtları:** Islak/e-imzalı tutanaklar, formlar ve **EBYS / HİTAP / KBS / MERNİS** entegrasyon çıktıları.
6. **İstisna Senaryoları ve Denetim Kontrolleri:** Sınır durumlar (`edge cases`) ve Sayıştay / iç denetim kontrol noktaları (`AUD-01` — `AUD-18`).

---

## ⚖️ Telif Hakkı ve Hukuki Bilgilendirme

* **5846 sayılı Fikir ve Sanat Eserleri Kanunu (FSEK) Madde 31** uyarınca; resmen yayımlanan kanun, Cumhurbaşkanlığı kararnamesi ve yönetmelik metinlerinin işlenmesi ve paylaşılması serbesttir. Bu depodaki iş analizi modelleri, veritabanı şemaları, algoritmalar ve dokümanlar **MIT Lisansı** kapsamında açık kaynak olarak sunulmuştur.
* **Sorumluluk Reddi:** Bu çalışmadaki analiz, şema ve algoritmalar 657 sayılı Kanun'un genel hükümleri esas alınarak hazırlanmış olup resmi hukuki mütalaa yerine geçmez. Uygulamada güncel mevzuat değişiklikleri için [Mevzuat Bilgi Sistemi](https://www.mevzuat.gov.tr) esas alınmalıdır.
