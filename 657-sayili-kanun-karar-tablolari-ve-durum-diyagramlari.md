# 657 Sayılı Devlet Memurları Kanunu — Karar Tabloları ve Durum Geçiş Diyagramları

**Belge Kodu:** DT-SM-657 | **Standart:** BABOK Decision Table & State Modeling

## 1. İzin Hakları Karar Tablosu (Madde 102–108, Ek Md. 43)
| İzin Türü | Süre / Limit | Maaş Etkisi | Terfi Etkisi | Özel Koşul / Kısıt |
| :--- | :--- | :--- | :--- | :--- |
| Yıllık İzin (1–10 Yıl) | 20 Gün (+4g Yol) | Tam Maaş | Dahil | 1 önceki yıl devreder (FIFO) |
| Yıllık İzin (10+ Yıl) | 30 Gün (+4g Yol) | Tam Maaş | Dahil | İzinde rapor alınırsa günler iade edilir |
| Analık İzni | 16 Hafta (8+8) | Tam Maaş | Dahil | Çoğul gebelikte doğum öncesi +2 hafta |
| Babalık / Evlilik / Ölüm | 10 Gün / 7 Gün | Tam Maaş | Dahil | Zorunlu izin (Amir takdir yetkisi yok) |
| Süt İzni | İlk 6 Ay 3s / İkinci 6 Ay 1.5s | Tam Maaş | Dahil | Ek Md. 43 yarım zamanlı çalışmada verilmez |
| Refakat İzni | 3 Ay (+3 Ay Uzatma) | Tam Maaş | Dahil | Hayati tehlike ibareli kurul raporu şart |
| Aylıksız İzin (Doğum / 5 Yıl) | 24 Ay / 1 Yıl (Max 2 Parça) | 0 TL (Ücretsiz) | Durdurur | Bitiminde 10 gün içinde dönüş zorunlu |

## 2. Disiplin Cezaları Yetki ve Zamanaşımı Karar Tablosu (Madde 125–136)
| Ceza | Soruşturma ZA | Ceza ZA | Savunma | Karar Mercii & Süresi | İtiraz Mercii & Süresi | Silinme |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Uyarma | 1 Ay | 2 Yıl | Min 7 Gün | Disiplin Amiri (15g) | Disiplin Kurulu (7g) | 5 Yıl |
| Kınama | 1 Ay | 2 Yıl | Min 7 Gün | Disiplin Amiri (15g) | Disiplin Kurulu (7g) | 5 Yıl |
| Aylıktan Kesme | 1 Ay | 2 Yıl | Min 7 Gün | Disiplin Amiri (15g) | Disiplin Kurulu (7g) | 10 Yıl |
| Kademe Durdurma | 1 Ay | 2 Yıl | Min 7 Gün | Disiplin Kurulu + Amir (30g) | YDK (7g) | 10 Yıl |
| Memurluktan Çıkarma | 6 Ay | 2 Yıl | Min 7g + Sözlü | YDK (6 Ay) | İdari Yargı (60g) | Silinmez |

## 3. Memuriyet Yaşam Döngüsü Durum Geçiş Diyagramı
```mermaid
stateDiagram-v2
    [*] --> AdayMemur : KPSS Atama (Md. 54)
    AdayMemur --> IlisikKesme : Başarısızlık / Kesme+ Ceza (3 Yıl Yasak)
    AdayMemur --> AsilMemur : 1-2 Yıl Sonunda Asalet Tasdiki (Md. 58)
    AsilMemur --> Acikta : Görevden Uzaklaştırma (2/3 Maaş - Md. 137)
    Acikta --> AsilMemur : Aklanma (1/3 Maaş İadesi - Md. 143)
    Acikta --> MemurluktanCikarma : YDK İhraç Kararı
    AsilMemur --> Cekilme : İstifa / Müstafi (6 Ay / 1y / 3y Bekleme)
    Cekilme --> AsilMemur : Bekleme Süresi Sonrası Dönüş (Max 2 Defa)
    AsilMemur --> Emekli_Vefat : Emeklilik veya Ölüm (Peşin Maaş İadesiz)
```
